# Concesionario Virtual VR – Showroom de Coches con A-Frame

> **Módulo:** Tecnologías Habilitadoras Digitales
> **UD:** UD 2 – Tecnologías habilitadoras digitales
> **RA:** RA2
> **Equipo:** Javier Quintana Rojo y Juan Chicharro Ruíz
> **Opción:** A) Sector profesional – Comercio y Marketing / Automoción

---

## 1. Descripción del Proyecto

Este proyecto consiste en un **tour virtual inmersivo desarrollado con A-Frame (WebVR)** que simula la experiencia de **visitar un concesionario de coches y realizar una compra de forma virtual**.

La experiencia se estructura en **tres escenas conectadas**, permitiendo al usuario:

* Explorar un entorno real mediante una **imagen 360º**.
* Acceder a un **showroom virtual** con atención comercial.
* Elegir un coche y **simular su compra** en un entorno 3D.

El objetivo es demostrar cómo las **Tecnologías Habilitadoras Digitales (THD)**, especialmente la Realidad Virtual, pueden transformar los procesos de marketing y venta en el sector de la automoción.

---

## 2. Tecnología Utilizada: A-Frame

A-Frame es un framework web de código abierto que permite crear experiencias de **realidad virtual accesibles desde el navegador**, sin necesidad de instalar software adicional.

| Característica | Descripción                    |
| -------------- | ------------------------------ |
| Lenguaje       | HTML + JavaScript              |
| Imágenes 360º  | `<a-sky>`                      |
| Modelos 3D     | `<a-box>`, `<a-gltf-model>`    |
| Interactividad | Eventos `onclick`, cursor VR   |
| Animaciones    | `animation`                    |
| VR             | WebXR (PC, móvil y gafas VR)   |
| Accesibilidad  | Aplicación web multiplataforma |

**THD relacionadas:** Realidad Virtual, WebXR, Digitalización comercial, Experiencias inmersivas.

---

## 3. Las 3 Escenas del Proyecto

| Escena   | Tipo | Función                                     |
| -------- | ---- | ------------------------------------------- |
| Escena 1 | 360º | Atracción y experiencia inicial del cliente |
| Escena 2 | 3D   | Showroom virtual y elección del producto    |
| Escena 3 | 3D   | Simulación del proceso de compra            |

---

## 4. Descripción de las Escenas

### Escena 1 – Concesionario 360º (Negocio)

* Imagen real **360º** del entorno del concesionario.
* Elemento interactivo (puerta/cartel) que permite acceder a la siguiente escena.
* Uso de `<a-sky>` para crear una experiencia inmersiva.

**Aplicación empresarial:** marketing digital, showroom virtual, captación de clientes sin desplazamientos físicos.

---

### Escena 2 – Showroom y Atención Comercial

* Escena 3D cerrada con **suelo, paredes y techo** texturizados.
* Modelo 3D de una **dependienta virtual** fija en la escena.
* Bocadillos de texto que simulan la atención al cliente.
* Dos **modelos 3D de coches** que giran lentamente para su visualización.
* El usuario puede **elegir un coche mediante clic**, quedando registrada su elección.

**Aplicación empresarial:** exposición de productos, atención comercial digital y venta asistida en entornos virtuales.

---

### Escena 3 – Proceso de Compra (Producto/Servicio)

* Visualización del coche seleccionado por el usuario (el otro desaparece).
* La dependienta muestra un **mensaje con el precio del vehículo**.
* Escena ambientada como zona de pago.
* Modelo 3D de dinero que el usuario puede interactuar para **simular la compra del coche**.
* Mensaje final de confirmación que indica la finalización de la experiencia.

**Aplicación empresarial:** simulación de compra, e-commerce inmersivo y formación comercial.

---

## 5. Relación con los Criterios de Evaluación (RA2)

### a) Tecnologías habilitadoras digitales

Se aplica la Realidad Virtual mediante A-Frame y WebXR, utilizando imágenes 360º, modelos 3D, animaciones e interactividad en un entorno web accesible.

---

### b) Desarrollo de productos y servicios

La experiencia representa un **servicio digital de showroom virtual**, donde el usuario puede explorar, comparar y seleccionar un producto (coche) antes de su compra.

---

### c) Sostenibilidad y eficiencia

* Reducción de desplazamientos físicos al concesionario.
* Disminución del consumo de recursos asociados a visitas presenciales.
* Assets optimizados que reducen tiempos de carga y consumo energético.

---

### d) Nuevos mercados

* Showrooms virtuales accesibles 24/7.
* Venta y promoción de vehículos en entornos inmersivos.
* Atención comercial remota mediante Realidad Virtual.

---

### e) Implicación en negocio y producto

* **Negocio:** captación y experiencia del cliente (Escena 1).
* **Proceso comercial:** exposición y elección del producto (Escena 2).
* **Producto/servicio:** simulación de compra (Escena 3).

---

### f) Entornos IT y OT

* **IT:** aplicación web VR accesible desde navegador y dispositivos VR.
* **OT (simulado):** uso de lógica básica en JavaScript para gestionar la elección del coche y el estado de la compra.
* Convergencia IT/OT mediante interacción del usuario y datos simples de estado.

---

### g) Informe técnico

Este README documenta de forma estructurada la tecnología utilizada, el funcionamiento de las escenas y su aplicación en el sector de la automoción.

---

## 6. Instrucciones de Uso

1. Acceder al proyecto a través de GitHub Pages.
2. Explorar el entorno 360º del concesionario.
3. Entrar al showroom y elegir un coche.
4. Simular la compra en la escena final.

---

## 7. Optimización Técnica

* Imagen 360º optimizada (< 2 MB).
* Modelos 3D optimizados (< 1 MB).
* Compatible con PC, móvil y gafas VR (WebXR).

---

## 8. Conclusión

Este proyecto muestra cómo la **Realidad Virtual aplicada al comercio y marketing** permite crear experiencias innovadoras de venta, mejorando la accesibilidad, la sostenibilidad y la experiencia del cliente en el sector del automóvil.

---

**Proyecto desarrollado con A-Frame – WebVR**
