---
title: Componentes de red (Routers, Switches, Firewalls)
tags:
  - CCNA
  - Fundamentos-redes
  - Hardware
  - Infraestructura
---

# Componentes de red (Routers, Switches, Firewalls)

Las redes de comunicaciones se dividen en dos grandes grupos de dispositivos: los **equipos finales** (que originan o consumen los datos) y los **equipos de infraestructura** (que transportan, encaminan y protegen el tráfico).


## Equipos finales (Endpoints)

Son los dispositivos que necesitan comunicarse entre sí y justifican la existencia de la red: ordenadores, teléfonos móviles, impresoras, dispositivos domóticos (cámaras, alarmas) o maquinaria industrial.

Para conectarse a una red, todo equipo final debe cumplir **dos requisitos**:
1. **Interfaz de conexión física o inalámbrica (NIC - *Network Interface Card*):** Adaptada al medio de transmisión utilizado (par trenzado RJ-45, fibra óptica o antena Wi-Fi).
2. **Pila de protocolos de red:** Software adecuado que permita a todos los participantes codificar, transmitir y entender los datos bajo las mismas reglas.


## Infraestructura de red cableada

Son los equipos encargados de mantener la red operativa y mover los flujos de datos entre puntos finales de forma transparente para el usuario.

* **Concentradores (*Hubs*) y Conmutadores (*Switches*):**
  * Operan dentro de la **red de área local (LAN)** dando conectividad directa a los equipos finales y moviendo tramas entre sus interfaces.
  * Los *hubs* fueron los primeros dispositivos de interconexión, pero quedaron obsoletos por sus limitaciones de rendimiento y colisiones, siendo reemplazados por los **switches**, que conmutan el tráfico de forma inteligente y eficiente.
* **Enrutadores (*Routers*):**
  * Permiten **interconectar distintas redes locales** (LAN) entre sí, haciendo posible la comunicación entre equipos remotos.
  * Encaminan el tráfico por la ruta más eficiente mediante protocolos de enrutamiento.
  * A diferencia de los switches, suelen tener **menos interfaces físicas**, pero cuentan con **mayor capacidad de procesamiento** para ejecutar algoritmos de enrutamiento y toma de decisiones en capa 3.


## Equipamiento de redes inalámbricas

Utilizan el espacio radioeléctrico como medio de transmisión y requieren equipos específicos para gestionar la movilidad y la conversión de señales:

* **Puntos de Acceso (AP - *Access Point*):**
  * Interconectan la red inalámbrica con la red cableada.
  * Actúan como conversores entre señales electromagnéticas (radiofrecuencia) e impulsos eléctricos (cable), además de integrar funciones de gestión avanzadas en modelos modernos.
* **Controladores Wi-Fi (WLC - *Wireless LAN Controller*):**
  * Gestionan de forma centralizada y coordinada múltiples puntos de acceso en infraestructuras medianas o grandes.
  * Garantizan la **movilidad (*roaming*)** sin pérdida de sesión cuando un usuario cambia de la cobertura de un AP a otro, y centralizan políticas de seguridad y calidad de servicio (QoS).


## Equipos de seguridad en red

Protegen la integridad, confidencialidad y disponibilidad de la información que circula por la infraestructura:

* **Cortafuegos (*Firewalls*):**
  * Permiten o bloquean flujos de tráfico según un conjunto de reglas predefinidas (puertos, direcciones IP, protocolos).
  * Los modelos actuales (*Next-Generation Firewalls*) realizan inspecciones profundas de paquetes más allá del simple filtrado básico.
* **Sistemas de Detección y Prevención de Intrusos (IDS / IPS):**
  * A diferencia del firewall (que evalúa el flujo y las reglas de acceso), los IDS/IPS **analizan el contenido (carga útil)** de los paquetes dentro del flujo para identificar patrones de ataque o tráfico malicioso y alertar (IDS) o bloquearlo activamente (IPS).

*(Nota: Existen otras soluciones complementarias como honeypots, sistemas anti-bot o mitigación Anti-DDoS, pero no forman parte de la infraestructura básica esencial de una red).*