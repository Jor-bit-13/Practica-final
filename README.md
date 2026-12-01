# Laboratorio L4: Defensa contra ataques de capa 2

**Video de demostración:** [Ver video en YouTube](https://youtu.be/2pvkfBNPxdU)

**Estudiante:** Jorge Emmanuel Sime Matos  
**Matrícula:** 2025-0763  
**Institución:** Instituto Tecnológico de las Américas (ITLA)

## Propósito

Implementar y verificar mecanismos de seguridad de capa 2 en una LAN de laboratorio aislada, utilizando GNS3, un router Cisco 2691, un switch Cisco IOSvL2, una PC VPCS y Kali Linux conectado mediante VMware VMnet2. El router proporciona DHCP legítimo y el switch controla el tráfico de los puertos de acceso.

## Topología

```mermaid
flowchart TD
    R["R1-0763 · Cisco 2691 · 7.63.0.1/24"] ---|"Fa0/0 ↔ Gi0/0"| S["SW1-0763 · IOSvL2 · VLAN 10 · 7.63.0.2/24"]
    S ---|"Gi0/1 ↔ E0"| P["PC1 · VPCS · 7.63.0.23/24"]
    S ---|"Gi0/2"| C["Cloud1 · VMnet2 solo host"]
    C --- K["Kali Linux · eth0 · 7.63.0.22/24"]
    S -.-|"Gi0/3 · shutdown"| V["VLAN 999 · AISLADOS"]
```

**Topología del laboratorio en GNS3**

![Topología con nombre, matrícula y direccionamiento](imagenes/27-topologia-final.png)

La captura documenta el diseño y la identificación de los equipos; estos aparecen detenidos en ese momento.

### Direccionamiento

Red de laboratorio: `7.63.0.0/24`, derivada de los últimos cuatro dígitos de la matrícula (0763). Se mantiene en un segmento virtual aislado, sin conexión a redes externas. Máscara: `255.255.255.0`.

| Equipo | Interfaz | IPv4 | Asignación | VLAN |
|---|---|---|---|---|
| R1-0763 | Fa0/0 | 7.63.0.1 | Estática | 10 |
| SW1-0763 | Vlan10 | 7.63.0.2 | Estática | 10 |
| PC1 | E0 | 7.63.0.23 | DHCP | 10 |
| Kali Linux | eth0 | 7.63.0.22 | DHCP | 10 |

Gateway: `7.63.0.1`. Las direcciones de clientes reflejan las concesiones observadas y pueden cambiar. PC1 obtuvo inicialmente `.21` y posteriormente `.23`. Rango legítimo: `.21`–`.100`.

## 1. Direccionamiento y conectividad base

Se configuraron los nombres de los equipos, la VLAN 10, la interfaz de administración y el servicio DHCP del router. PC1 respondió a las pruebas contra el router y el switch; Kali registró cuatro respuestas de cuatro al probar cada uno de los tres destinos.

**Concesiones DHCP y estado del router**

![Concesiones DHCP y estado del router](imagenes/01-dhcp-router.png)

**VLAN e interfaces del switch**

![VLAN e interfaces del switch](imagenes/02-vlan-switch.png)

**Direccionamiento y conectividad de PC1**

![Direccionamiento y conectividad de PC1](imagenes/03-conectividad-pc1.png)

**Conectividad de Kali Linux**

![Conectividad de Kali Linux](imagenes/04-conectividad-kali.png)

## 2. DHCP Snooping

Con la protección desactivada y el servicio DHCP legítimo detenido temporalmente, PC1 recibió la dirección `7.63.0.177` del servidor de prueba en Kali (`7.63.0.22`). Se habilitó DHCP Snooping en VLAN 10, se declaró Gi0/0 confiable y se aplicó un límite de 10 paquetes DHCP por segundo en Gi0/1 y Gi0/2. En la prueba posterior PC1 no obtuvo una oferta; al restaurar DHCP legítimo, recibió `7.63.0.23` del router.

El contador de descartes DHCP mostrado en la captura fue cero, de modo que la ausencia de oferta es evidencia de comportamiento observado, no prueba concluyente del descarte de un paquete específico. La tabla de bindings sí registró los dos clientes legítimos.

**Concesión del servidor DHCP de prueba**

![Concesión del servidor DHCP de prueba](imagenes/05-dhcp-falso.png)

**Estado de DHCP Snooping y límites de tasa**

![Estado de DHCP Snooping y límites de tasa](imagenes/06-dhcp-snooping.png)

**Ausencia de oferta durante la prueba con protección**

![Ausencia de oferta durante la prueba con protección](imagenes/07-dhcp-sin-oferta.png)

**Estadísticas observadas**

![Estadísticas observadas](imagenes/08-dhcp-estadisticas.png)

**Restauración de DHCP legítimo**

![Restauración de DHCP legítimo](imagenes/09-dhcp-legitimo.png)

**Tabla de bindings**

![Tabla de bindings](imagenes/10-dhcp-bindings.png)

## 3. Dynamic ARP Inspection (DAI)

DAI se habilitó en VLAN 10. Gi0/0 se configuró como confiable y los puertos de clientes como no confiables, con un límite de 15 paquetes ARP por segundo. DAI comprueba las asociaciones IP–MAC utilizando la tabla de DHCP Snooping.

En la prueba de una dirección secundaria sin binding autorizado (`7.63.0.240`), Wireshark registró cinco solicitudes ARP procedentes de Kali. El contador de descartes pasó de 0 a 5 y los registros identificaron Gi0/2, VLAN 10. Esta primera prueba validó el filtrado de asociaciones no autorizadas. En una segunda demostración, PC1 registró la IP del gateway (`7.63.0.1`) asociada a la MAC de Kali (`00:0c:29:b7:47:16`) en lugar de la MAC legítima del router (`c0:01:09:38:00:00`). La terminal de Kali mostró respuestas ARP de suplantación. Con DAI activo, el contador registró 310 descartes acumulados y los registros identificaron respuestas ARP inválidas procedentes de Gi0/2; el contador incluye también otros descartes ARP, por lo que no representa exclusivamente respuestas de suplantación.

![Tabla ARP alterada de PC1](imagenes/33-arp-spoofing-pc1.png)

![Demostración ARP desde Kali](imagenes/34-arp-spoofing-kali.png)

![Estadísticas de DAI](imagenes/35-dai-estadisticas-ataque.png)

![Registros de descartes](imagenes/36-dai-registros-ataque.png)

**Asociación ARP legítima del gateway**

![Asociación ARP legítima del gateway](imagenes/11-arp-legitimo.png)

**DAI activo en VLAN 10**

![DAI activo en VLAN 10](imagenes/12-dai-activado.png)

**Confianza y límite ARP de interfaces**

![Confianza y límite ARP de interfaces](imagenes/13-dai-interfaces.png)

**Cinco solicitudes ARP de prueba**

![Cinco solicitudes ARP de prueba](imagenes/14-arp-prueba-wireshark.png)

**Cinco descartes y registros de DAI**

![Cinco descartes y registros de DAI](imagenes/15-dai-descartes.png)

## 4. Port Security

Se habilitó Port Security en Gi0/1 y Gi0/2, con un máximo de dos direcciones MAC, aprendizaje sticky y acción shutdown. Gi0/2 tenía dos MAC aprendidas. Durante la prueba de una tercera dirección MAC, el switch registró una violación y cambió el estado a Secure-shutdown. El puerto apareció en err-disabled con motivo `psecure-violation`.

Después de restablecer la MAC original de Kali y recuperar el puerto, Gi0/2 volvió a connected y se recuperaron los bindings. Posteriormente se realizó una prueba limitada de MAC Flooding de 20 paquetes en el segmento aislado. Sin Port Security en Gi0/2, la tabla de VLAN 10 mostró 22 entradas dinámicas y una estática (23 en total). Tras restaurar Port Security y repetir la prueba, Gi0/2 registró una violación, pasó a Secure-shutdown y quedó en err-disabled por `psecure-violation`. La prueba demuestra aprendizaje de múltiples direcciones y el bloqueo por exceso del límite, sin saturar por completo la tabla MAC.

![Prueba inicial de MAC Flooding](imagenes/37-mac-flooding-kali.png)

![Tabla MAC tras la prueba](imagenes/38-mac-flooding-tabla.png)

![Restauración de Port Security](imagenes/40-port-security-restaurado.png)

![Segunda prueba con protección](imagenes/39-mac-flooding-con-proteccion.png)

![Violación de Port Security](imagenes/41-mac-flooding-violacion.png)

![Estado err-disabled](imagenes/42-mac-flooding-err-disabled.png)

![Registro del bloqueo](imagenes/43-mac-flooding-log.png)

**Estado inicial de Port Security**

![Estado inicial de Port Security](imagenes/16-port-security-antes.png)

**Violación y estado Secure-shutdown**

![Violación y estado Secure-shutdown](imagenes/17-port-security-violacion.png)

**Puerto err-disabled por Port Security**

![Puerto err-disabled por Port Security](imagenes/18-port-err-disabled.png)

**Recuperación del puerto tras la prueba**

![Recuperación del puerto tras la prueba](imagenes/25-recuperacion-port-security.png)

**Bindings después de recuperar el puerto**

![Bindings después de recuperar el puerto](imagenes/26-bindings-recuperados.png)

## 5. STP y protección de puertos

Se aplicaron PortFast y BPDU Guard en Gi0/1 y Gi0/2, Root Guard en Gi0/0 y se deshabilitó la negociación DTP en los cuatro puertos. Gi0/3 quedó asignado a VLAN 999 y administrativamente apagado.

Para verificar BPDU Guard, se utilizó temporalmente un switch EtherSwitch adicional conectado mediante un solo enlace. Se separó la prueba de Port Security para que no interfiriera. Los registros confirmaron la recepción de una BPDU y la transición de Gi0/2 a err-disable por motivo `bpduguard`. El switch adicional no forma parte de la topología definitiva. Los registros muestran el evento histórico, no el estado actual del puerto.

**PortFast y BPDU Guard por interfaz**

![PortFast y BPDU Guard por interfaz](imagenes/19-portfast-bpduguard.png)

**Root Guard en Gi0/0**

![Root Guard en Gi0/0](imagenes/20-root-guard.png)

**Negociación de trunking desactivada**

![Negociación de trunking desactivada](imagenes/21-dtp-desactivado.png)

**Gi0/3 apagado en VLAN 999**

![Gi0/3 apagado en VLAN 999](imagenes/22-vlan-aislada.png)

**BPDU recibida y deshabilitación**

![BPDU recibida y deshabilitación](imagenes/23-bpduguard-activacion.png)

**Registro err-disable por BPDU Guard**

![Registro err-disable por BPDU Guard](imagenes/24-bpduguard-err-disabled.png)

## Verificación final de las protecciones

Las siguientes capturas documentan el estado de la red después de la recuperación de los puertos, antes de las demostraciones adicionales de ARP Spoofing y MAC Flooding.

**Estado de los puertos y VLAN 999**

![Estado de puertos](imagenes/28-estado-final-puertos.png)

**Port Security: límite de dos MAC y acción shutdown**

![Port Security](imagenes/29-port-security-final.png)

**Bindings DHCP de ambos clientes**

![Bindings](imagenes/30-bindings-final.png)

**Estadísticas DAI: 162 paquetes reenviados y 5 descartados**

![Estadísticas DAI](imagenes/31-dai-estadisticas-final.png)

**PortFast y BPDU Guard habilitados en Gi0/2**

![BPDU Guard](imagenes/32-bpduguard-final.png)

## Configuraciones

La carpeta [configuraciones](configuraciones/) contiene las configuraciones transcritas de las capturas de `show running-config` de ambos equipos. Se conservaron las líneas de configuración visibles y se normalizaron los separadores `!`.

- [R1-0763.txt](configuraciones/R1-0763.txt)
- [SW1-0763.txt](configuraciones/SW1-0763.txt)

El modo de violación shutdown de Port Security corresponde al valor predeterminado y se verifica en las capturas de estado. Las VLAN se documentan también mediante `show vlan brief`.

## Conclusión

Las pruebas documentadas verifican la conectividad base, el aprendizaje de bindings DHCP, la alteración de la tabla ARP y el descarte de tráfico ARP inválido, el aprendizaje de múltiples MAC y la violación de Port Security y la activación de BPDU Guard. También se verificó la configuración de Root Guard, DTP y el puerto aislado. Se observó un aviso de incompatibilidad de dúplex entre el router y el switch; las pruebas de conectividad realizadas fueron satisfactorias.