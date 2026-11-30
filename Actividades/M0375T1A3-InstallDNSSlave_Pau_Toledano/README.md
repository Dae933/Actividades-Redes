# M0375T1A3 – Instalación de un servidor DNS esclavo (BIND9)

**Autor:** Pau Toledano
**Entorno:** Proxmox VE 9.2 (clúster `cluster-fp`, nodo `pau`)
**Software:** Debian 12 (contenedores LXC) + BIND 9.18

## 1. Objetivo

Montar un servidor DNS **maestro (primario)** y un servidor DNS **esclavo (secundario)** con BIND9. El esclavo obtiene la zona del maestro mediante transferencia de zona (AXFR/IXFR) y se mantiene sincronizado cuando la zona cambia.

## 2. Esquema del laboratorio

| Máquina | ID | Rol | IP | Red |
|---|---|---|---|---|
| `dns-master-pau` | CT 106 | DNS maestro (`ns1`) | 10.10.10.11/24 | `vmbr1` (red aislada del lab) |
| `dns-slave-pau` | CT 107 | DNS esclavo (`ns2`) | 10.10.10.12/24 | `vmbr1` |
| `nginx-pau` | CT 101 | Servidor web (registro en la zona) | 10.10.10.10/24 | `vmbr1` |

- Zona: **`pau.lab`**
- Gateway de la red del lab: 10.10.10.1
- Cada contenedor: Debian 12, 512 MB de RAM, 1 vCPU, disco de 4 GB, sin privilegios.

![Contenedores creados](img/01-contenedores.jpg)

## 3. Creación de los contenedores

Desde la consola del nodo `pau` (Proxmox → nodo → Consola):

```bash
for n in "106 dns-master-pau 11" "107 dns-slave-pau 12"; do
  set -- $n
  pct create $1 local:vztmpl/debian-12-standard_12.12-1_amd64.tar.zst \
    --hostname $2 --memory 512 --cores 1 --rootfs local-lvm:4 \
    --net0 name=eth0,bridge=vmbr1,ip=10.10.10.$3/24,gw=10.10.10.1 \
    --nameserver 1.1.1.1 --unprivileged 1 --onboot 0 \
    --description "M0375T1A3 - DNS BIND9 ($2)" && pct start $1
done
```

Después se fijó la contraseña de root en ambos contenedores y se anotaron usuario y contraseña en el campo **Notas** de cada CT en Proxmox:

```bash
for i in 106 107; do pct exec $i -- bash -c 'echo root:123456 | chpasswd'; done
```

| Contenedor | Usuario | Contraseña |
|---|---|---|
| `dns-master-pau` (CT 106) | root | 123456 |
| `dns-slave-pau` (CT 107) | root | 123456 |

> Credenciales de laboratorio (red aislada `vmbr1`), no aptas para producción.

## 4. Instalación de BIND9

La red `vmbr1` está aislada y no tiene salida a internet, así que para instalar los paquetes se pasaron temporalmente los dos contenedores a `vmbr0` (DHCP), se instaló BIND y se devolvieron a `vmbr1` con su IP fija:

```bash
# Salida a internet temporal
for i in 106 107; do pct set $i -net0 name=eth0,bridge=vmbr0,ip=dhcp; pct reboot $i; done

# Instalación en ambos
for i in 106 107; do
  pct exec $i -- bash -c 'apt-get update && apt-get install -y bind9 bind9-utils bind9-dnsutils'
done

# Vuelta a la red aislada con IP fija
pct set 106 -net0 name=eth0,bridge=vmbr1,ip=10.10.10.11/24,gw=10.10.10.1
pct set 107 -net0 name=eth0,bridge=vmbr1,ip=10.10.10.12/24,gw=10.10.10.1
pct reboot 106; pct reboot 107
```

Versión instalada: BIND 9.18.49 (Debian 12).

## 5. Configuración del maestro (CT 106 – 10.10.10.11)

Los ficheros completos están en [`config/master/`](config/master).

**`/etc/bind/named.conf.options`**

```
options {
        directory "/var/cache/bind";
        listen-on { 127.0.0.1; 10.10.10.11; };
        listen-on-v6 { none; };
        allow-query { any; };
        recursion no;
        allow-transfer { none; };
        dnssec-validation no;
};
```

**`/etc/bind/named.conf.local`**

```
zone "pau.lab" {
        type primary;
        file "/etc/bind/zones/db.pau.lab";
        notify yes;
        allow-transfer { 10.10.10.12; };
        also-notify { 10.10.10.12; };
};
```

- `allow-transfer` limita la transferencia de zona **solo** a la IP del esclavo.
- `notify yes` + `also-notify` hacen que el maestro avise al esclavo cuando cambia la zona.

**`/etc/bind/zones/db.pau.lab`** (versión inicial, serial `2026113001`)

```
$TTL 86400
@       IN SOA  ns1.pau.lab. admin.pau.lab. (
                2026113001 ; serial
                3600       ; refresh
                1800       ; retry
                604800     ; expire
                86400 )    ; negative cache TTL
@       IN NS   ns1.pau.lab.
@       IN NS   ns2.pau.lab.
ns1     IN A    10.10.10.11
ns2     IN A    10.10.10.12
nginx   IN A    10.10.10.10
www     IN CNAME nginx
```

Comprobación y arranque:

```bash
mkdir -p /etc/bind/zones
named-checkconf
named-checkzone pau.lab /etc/bind/zones/db.pau.lab
systemctl restart named
systemctl is-active named
```

Resultado: `zone pau.lab/IN: loaded serial 2026113001` → `OK` → `active`.

## 6. Configuración del esclavo (CT 107 – 10.10.10.12)

Los ficheros completos están en [`config/slave/`](config/slave).

**`/etc/bind/named.conf.options`**: igual que el del maestro, cambiando `listen-on` a `10.10.10.12`.

**`/etc/bind/named.conf.local`**

```
zone "pau.lab" {
        type secondary;
        primaries { 10.10.10.11; };
        file "/var/cache/bind/db.pau.lab";
};
```

- `type secondary` y `primaries` indican de dónde se descarga la zona.
- El fichero de zona lo escribe BIND automáticamente en `/var/cache/bind/` (no se edita a mano).

```bash
named-checkconf
systemctl restart named
ls -l /var/cache/bind/     # aparece db.pau.lab tras la transferencia
```

## 7. Verificación

### 7.1 Las dos IP responden con la misma zona

```bash
dig +short @10.10.10.11 SOA pau.lab
dig +short @10.10.10.12 SOA pau.lab
```

Ambas devuelven `ns1.pau.lab. admin.pau.lab. 2026113001 3600 1800 604800 86400`.

### 7.2 Propagación de un cambio

En el maestro se incrementa el serial a `2026113002`, se añade un registro `test` y se recarga la zona:

```bash
sed -i 's/2026113001/2026113002/' /etc/bind/zones/db.pau.lab
echo "test    IN A    10.10.10.99" >> /etc/bind/zones/db.pau.lab
rndc reload
dig +short @10.10.10.12 test.pau.lab      # → 10.10.10.99
dig +short @10.10.10.12 SOA pau.lab       # → serial 2026113002
```

El esclavo recibe el aviso (NOTIFY), hace la transferencia y responde con el nuevo registro y el nuevo serial.

### 7.3 Transferencia no autorizada

Desde una IP que no es la del esclavo (se probó desde el propio maestro, 10.10.10.11) la transferencia se rechaza:

```bash
dig @10.10.10.11 AXFR pau.lab      # → ; Transfer failed.
```

### 7.4 Registro del esclavo

```bash
journalctl -u named --no-pager | grep -iE "transfer|pau.lab"
```

Se ve `Transfer started`, `Transfer status: success` y `transferred serial 2026113002`.

![Verificación de la replicación](img/04-verificacion-replicacion.jpg)

## 8. Conclusión

El esclavo `ns2` (10.10.10.12) replica automáticamente la zona `pau.lab` desde el maestro `ns1` (10.10.10.11): carga la zona al arrancar, se actualiza cuando sube el serial y el maestro solo permite transferencias a esa IP.

## 9. Notas

- El nombre de la zona (`pau.lab`), las IP y los nombres de los registros son los usados en este laboratorio; se pueden cambiar sin alterar el procedimiento.
- El registro `test` y el serial `2026113002` quedaron en la zona tras la prueba de propagación (ver `config/master/db.pau.lab`).
