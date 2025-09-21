# W1D1 - OSI vs TCP/IP (mis notas)

- Diferencias clave

## Diferencias clave entre OSI y TCP/IP

| Característica | OSI (Open Systems Interconnection)                                         | TCP/IP (Transmission Control Protocol/Internet Protocol) |
| -------------- | -------------------------------------------------------------------------- | -------------------------------------------------------- |
| Capas          | 7 capas: Aplicación, Presentación, Sesión, Transporte, Red, Enlace, Física | 4 capas: Aplicación, Transporte, Internet, Acceso a red  |
| Propósito      | Modelo teórico para entender cómo se comunican los sistemas                | Modelo práctico usado en Internet                        |
| Desarrollo     | Por ISO (organización internacional)                                       | Por DoD (Departamento de Defensa de EE. UU.)             |
| Enfoque        | Conceptual, detallado                                                      | Funcional, orientado a implementación                    |
| Flexibilidad   | Muy detallado, más difícil de implementar                                  | Más simple y práctico                                    |

---
- Tabla de mapeo
## Tabla de mapeo OSI ↔ TCP/IP

| Capa OSI        | Función                             | Capa TCP/IP equivalente | Ejemplo de protocolo      |
| --------------- | ----------------------------------- | ----------------------- | ------------------------- |
| 7. Aplicación   | Interfaz usuario-aplicación         | Aplicación              | HTTP, FTP, SMTP, DNS      |
| 6. Presentación | Formato, cifrado, compresión        | Aplicación              | SSL/TLS, JPEG, MPEG       |
| 5. Sesión       | Control de conexión, sincronización | Aplicación              | NetBIOS, RPC              |
| 4. Transporte   | Transferencia confiable de datos    | Transporte              | TCP, UDP                  |
| 3. Red          | Enrutamiento y direccionamiento     | Internet                | IP, ICMP, ARP             |
| 2. Enlace       | Dirección física, acceso al medio   | Acceso a red            | Ethernet, Wi-Fi, PPP      |
| 1. Física       | Señales, transmisión de bits        | Acceso a red

- Comandos útiles del día
## Comandos útiles del día (para práctica)

* `ping <host>` → Prueba conectividad y latencia.
* `traceroute <host>` / `tracert <host>` → Muestra ruta de paquetes.
* `nslookup <dominio>` → Consulta DNS.
* `ip a` / `ifconfig` → Ver IPs locales y estado de interfaces.
* `netstat -r` → Ver tabla de rutas.
* `arp -a` → Mostrar tabla ARP.

## Practicas

* Tu IP e interfaz (ip -br addr), tu gateway (ip route).

ip -br addr
	lo               UNKNOWN        127.0.0.1/8 ::1/128
	eth0             UP             172.28.152.124/20 fe80::215:5dff:fe5f:28d/64

* Latencias promedio de los 2 pings.

ping -c 4 1.1.1.1
	PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
	64 bytes from 1.1.1.1: icmp_seq=1 ttl=56 time=33.2 ms
	64 bytes from 1.1.1.1: icmp_seq=2 ttl=56 time=34.2 ms

* Primeros saltos de traceroute.

traceroute github.com
	traceroute to github.com (4.228.31.150), 30 hops max, 60 byte packets
 	1  DESKTOP-1C7LD7V.mshome.net (172.28.144.1)  0.270 ms  0.253 ms  0.245 ms
 	2  192.168.0.1 (192.168.0.1)  9.101 ms  10.112 ms  10.087 ms
 	3  * * *
 	4  * * *

* Resultado de dig +short.

dig +short A github.com
	4.228.31.150

