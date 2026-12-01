# 🌐 Prácticas de Redes y Cisco Packet Tracer

Este repositorio recopila una serie de laboratorios, topologías y configuraciones de red desarrolladas en **Cisco Packet Tracer**. El objetivo de este portafolio es demostrar conocimientos prácticos en el diseño, implementación, direccionamiento y solución de problemas (*troubleshooting*) en infraestructuras de red.

## 🛠️ Tecnologías y Protocolos Aplicados

* **Direccionamiento IP:** Subneteo (FLSM / VLSM), IPv4 e IPv6.
* **Conmutación (Switching):** Configuración básica de switches, VLANs, enlaces troncales (802.1Q), seguridad de puertos (*Port Security*) y Spanning Tree Protocol (STP).
* **Enrutamiento (Routing):** Enrutamiento estático, rutas por defecto, Enrutamiento Inter-VLAN (*Router-on-a-Stick*) y protocolos dinámicos (RIPv2, OSPF, EIGRP).
* **Servicios de Red:** Configuración de servidores DHCP, DNS, HTTP/HTTPS, FTP y NAT/PAT.
* **Seguridad:** Listas de Control de Acceso (ACLs estándar y extendidas) y acceso remoto seguro mediante SSH.

## 📂 Estructura del Repositorio

| Archivo / Carpeta | Descripción de la Práctica | Conceptos Clave |
| :--- | :--- | :--- |
| `Topologia_Basica` | Configuración inicial de dispositivos finales y conectividad punto a punto. | Direccionamiento IPv4, `ping`, CLI básico |
| `Subneteo_VLSM` | Diseño de red empresarial optimizando bloques de direcciones IP. | VLSM, Máscaras de subred, Gateway |
| `VLANs_InterVLAN` | Segmentación lógica de departamentos y comunicación entre subredes. | VLANs, Trunking, Subinterfaces |
| `Enrutamiento_OSPF` | Interconexión de múltiples sucursales mediante enrutamiento dinámico. | OSPF área única, Tablas de enrutamiento |
| `Servicios_y_ACL` | Implementación de servicios de red y filtrado de tráfico no autorizado. | DHCP, DNS, NAT, ACLs |


## 🚀 Cómo abrir las prácticas

1. Descarga e instala **Cisco Packet Tracer** (versión 8.0 o superior recomendada) desde [Cisco Networking Academy](https://www.netacad.com/).
2. Clona este repositorio o descarga el archivo `.pkt` que desees revisar:
   ```bash
   git clone [https://github.com/LuisRoldanC/Redes.git](https://github.com/LuisRoldanC/Redes.git)
