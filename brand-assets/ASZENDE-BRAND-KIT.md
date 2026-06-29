# Aszende — Brand Kit & Demo Reference

Material de referencia consolidado para la demo de **Aszende** (https://www.aszende.com).

Empresa familiar española con **50 años** de experiencia en fabricación de ascensores, montacargas, escaleras mecánicas, accesibilidad, puertas automáticas y rehabilitación. **17 delegaciones** en España.

Tagline: **«Ascensores que mueven vidas»**

---

## 1. Identidad visual

### Logo

- Archivo: `aszende-logo.png` (1024×221, fondo transparente)
- Composición: wordmark **"Aszende"** en gris + acento **`^`** (chevron arriba) en azul corporativo.

### Paleta de colores extraída

| Rol | HEX | RGB | Uso |
|---|---|---|---|
| **Azul corporativo** (primario) | `#0492D4` | `rgb(4, 146, 212)` | Acento `^`, CTA, links, iconos clave |
| **Gris corporativo** (texto) | `#6B6A6A` | `rgb(107, 106, 106)` | Wordmark, titulares, cuerpo de texto oscuro |
| Azul botón "MiAszende" | `#4286C4` | `rgb(66, 134, 196)` | Botón header (variante más suave del primario) |
| Blanco | `#FFFFFF` | — | Fondos, texto sobre azul |
| Negro neutro | `#1A1A1A` | — | Texto headers cuando se requiere más contraste |

### Sugerencia de paleta extendida (para UI)

```css
:root {
  /* Marca */
  --aszende-blue:        #0492D4;
  --aszende-blue-hover:  #0378AE;
  --aszende-blue-soft:   #4286C4;
  --aszende-blue-light:  #E6F4FB;
  --aszende-gray:        #6B6A6A;
  --aszende-gray-dark:   #4A4A4A;
  --aszende-gray-light:  #F4F4F4;
  --aszende-white:       #FFFFFF;
  --aszende-text:        #1A1A1A;
}
```

---

## 2. Arquitectura de información (web)

La home se estructura en **7 bloques numerados** (01 → 07):

| # | Bloque | Claim |
|---|---|---|
| 01 | **Soluciones** | «Te ayudamos a llegar tan arriba como quieras» |
| 02 | **Mantenimiento** | «Siempre perfectos. Igual que tú antes de una cita» |
| 03 | **Productos** | «La vida nunca para de moverse. Nuestros productos, tampoco» |
| 04 | **¿A quién ayudamos?** | «Cada cliente, una necesidad» |
| 05 | **Empresa** | Familiar, nacional, 17 delegaciones |
| 06 | **Blog** | Noticias y novedades del sector |
| 07 | **Contacto** | Formulario + Mi Aszende |

### Soluciones (líneas de negocio)

1. Ascensores y Montacargas (Nueva ITC 2024, Obra Nueva, Grandes Reformas, Edificios sin Ascensor, Industrial, Vivienda Unifamiliar)
2. Escaleras Mecánicas (Escaleras, Pasillos Móviles)
3. Accesibilidad (Barreras arquitectónicas, Subvenciones)
4. Puertas Automáticas (Instalación, Normativa, Automatización)
5. Edificios (Rehabilitación de Fachadas, Reforma de Portales)
6. **Tecnología propia**:
   - **AZ-KEY** — Sistema de acceso
   - **ARM** — Mantenimiento predictivo

### Productos (catálogo)

- **Ascensores**: Eléctrico Micro GRL Mochila, Eléctrico GRL Pórtico, GRL Pórtico Grandes Cargas, Hidráulico, para casas
- **Montacargas**: Montacargas, Montacoches, Montacamillas, Montaplatos
- **Escaleras Mecánicas**: Escaleras, Pasillos Móviles
- **Accesibilidad**: Plataformas Verticales, Plataformas con Estructura, Plataformas Salvaescaleras, Sillas Salvaescaleras, Sillas Piscina, Homelift
- **Puertas Automáticas**: Garaje, Industriales, Comercio/Retail
- **Mandos**: Catálogo de mandos personalizables

### Segmentos cliente ("A quién ayudamos")

1. Viviendas particulares
2. Comunidades de vecinos/as
3. Administradores/as de fincas
4. Profesionales técnicos/as

### Mantenimiento

Multimarca 24/7, contratos a medida para: Ascensores, Montacargas, Escaleras Mecánicas, Accesibilidad, Puertas Automáticas.

### Delegaciones (17)

Alicante · Barcelona · Bilbao · Castellón · Donostia · Girona · Granollers · Lleida · Logroño · Madrid · Manresa · Murcia · Santander · Tarragona · Valencia · Vilanova i la Geltrú · Zaragoza

### Idiomas soportados

ES · CA · EN

---

## 3. Áreas privadas / autoservicio cliente

- **MiAszende** — portal de cliente (botón azul `#4286C4` en header).
- **Solicita Presupuesto** — CTA secundario.

---

## 4. Formulario de contacto (campos)

- Persona de contacto*
- Teléfono*
- Email*
- Población*
- Dirección*
- Código Postal*
- Interesado en* (picklist: Instalación Ascensor, Mantenimiento, Obra Nueva, Accesibilidad, Montacargas, Edificio sin ascensor, Fachadas, Puertas automáticas, Escaleras mecánicas, Otros)
- Disponibilidad horaria
- Cómo nos has conocido* (Web, Publicidad exterior, RRSS, Recomendación, Llamada, Evento, Email, Otro)
- Mensaje*
- Consents: aviso legal + comunicaciones comerciales

---

## 5. Datos de contacto

- Email: **info@aszende.com**
- Web: **https://www.aszende.com**
- Cobertura: nacional (España) con 17 delegaciones

---

## 6. Notas de tono y posicionamiento

- **Familiar y cercano** — empresa familiar, trato personalizado.
- **Técnico y fiable** — 50 años, fabricación propia, equipo propio.
- **Innovador** — tecnología propia (AZ-KEY, ARM mantenimiento predictivo).
- **Inclusivo** — foco en accesibilidad y movilidad reducida.
- Lenguaje en **inclusivo** ("administradores/as", "vecinos/as", "profesionales técnicos/as").

---

## 7. Posibles ángulos de demo (Salesforce / Revenue Cloud / Agentforce / etc.)

Cuando me digas qué demo quieres construir, podemos aprovechar este contexto en, por ejemplo:

- **Field Service** — gestión de las 17 delegaciones, mantenimiento predictivo (ARM), técnicos, contratos 24/7 multimarca.
- **Revenue Cloud / CPQ** — configurador de ascensor (modelo, capacidad, velocidad, acabados, mandos AZ-KEY), montacargas, accesibilidad → presupuesto online.
- **Service Cloud** — portal **MiAszende** (incidencias, contratos, avisos, mantenimiento).
- **Marketing Cloud / Data Cloud** — formulario de contacto + canal "Cómo nos has conocido" para multitouch attribution.
- **Agentforce** — agente "Aszende Assistant" para:
  - Calificar leads del formulario.
  - Resolver dudas sobre normativa ITC AEM 1 / ITC 2024.
  - Asesorar sobre subvenciones de accesibilidad.
  - Gestionar incidencias de mantenimiento en portal MiAszende.
- **Experience Cloud** — portal cliente (MiAszende), portal administradores de fincas, portal profesionales técnicos.

---

> Ya tengo el logo, los colores, la estructura web y el catálogo de productos guardados en `brand-assets/`. Dime qué tipo de demo quieres construir y con qué cloud/producto Salesforce, y arrancamos.
