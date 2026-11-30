# Guía del Taller (TA 1.0h): Elaboración de Organizadores Gráficos con NotebookLM y Draw.io

**Institución:** Escuela Superior Politécnica Agropecuaria de Manabí Manuel Félix López (ESPAM MFL)  
**Carrera:** Desarrollo de Software (Modalidad en Línea)  
**Asignatura:** Programación Orientada a Objetos (`CDS-0201`) — Sesión 15 (`30/11/2026` • `17:00 – 19:00`)  
**Metodología / Técnica:** `TALLERES` • `ACTIVIDADES PRÁCTICAS`  
**Escenarios SGA:** AULA VIRTUAL / PLATAFORMA LMS • ENTORNOS VIRTUALES DE COLABORACIÓN Y VIDEOCONFERENCIA  
**Docente:** Ing. Luiggi Alexander Jalca Saltos

---

## 1. Propósito del Taller

Elaborar **dos organizadores gráficos claros y complementarios** sobre las relaciones entre clases (**Asociación**, **Agregación** y **Composición**) utilizando exclusivamente **NotebookLM** y **Draw.io**, e integrarlos en un **documento PDF único** para subir en la **Tarea de Moodle**.

---

## 2. Paso a Paso por Herramienta

### Herramienta 1: NotebookLM (Organizador Conceptual / Mapa Mental)
1. Ingresa a **NotebookLM** (`notebooklm.google.com`) y crea un cuaderno titulado `POO_S15_Relaciones_Clases`.
2. Carga como fuentes los apuntes de la sesión (o exporta el texto de las diapositivas de Clase 15).
3. Genera un **Mapa Mental / Esquema Conceptual** que sintetice:
   - Definición de **Asociación**, **Agregación** y **Composición**.
   - Diferencia de **ciclo de vida** (¿qué ocurre con las partes cuando se elimina el objeto contenedor?).
   - 1 ejemplo de vida real y 1 ejemplo en software por cada relación.
4. Descarga o captura en alta resolución el mapa mental/esquema generado para insertarlo en tu documento PDF.

### Herramienta 2: Draw.io (Cuadro Comparativo Visual + Diagrama UML)
1. Ingresa a **Draw.io** (`app.diagrams.net`) y crea un diagrama con dos secciones claras:
   - **Sección A — Cuadro Comparativo Visual:** Comparación entre Asociación (`──`), Agregación (`◇──`) y Composición (`◆──`) indicando símbolo UML, frase clave ("usa", "tiene un", "parte de"), dependencia de ciclo de vida y cómo se programa en Java.
   - **Sección B — Diagrama UML del Taller (`Pedido` ◆── `DetallePedido` ◇── `Producto`):**
     - `Pedido` con sus atributos (`- codigo: String`, `- cliente: String`, `- detalles: List<DetallePedido>`) y métodos (`+ agregarDetalle(Producto, int): void`, `+ calcularTotal(): double`, `+ cancelarPedido(): void`).
     - `DetallePedido` con atributos (`- producto: Producto`, `- cantidad: int`) y métodos (`+ calcularSubtotal(): double`, `+ obtenerLinea(): String`).
     - `Producto` con atributos (`- codigo: String`, `- nombre: String`, `- precio: double`) y getters.
     - Conectores exactos: **rombo negro relleno (`◆`)** en `Pedido` hacia `DetallePedido` (`1` a `1..*`) y **rombo blanco hueco (`◇`)** en `DetallePedido` hacia `Producto` (`0..*` a `1`).
2. Exporta tu trabajo desde Draw.io como imagen **PNG de alta resolución** (`Archivo → Exportar como → PNG`, escala 200%).

---

## 3. Estructura del Documento PDF a Subir en Moodle

1. **Carátula oficial ESPAM MFL** (asignatura, docente, estudiante, fecha `30/11/2026`).
2. **Organizador Gráfico 1 (NotebookLM):** imagen nítida + 3 líneas de reflexión personal sobre la síntesis obtenida.
3. **Organizador Gráfico 2 (Draw.io):** cuadro comparativo visual + diagrama UML completo de `Pedido`, `DetallePedido` y `Producto`.
4. **Evidencia Práctica en Java (`clase15u2_pedido_detalle_base/`):** código completado de los 5 `TODO` y captura legible de la ejecución en consola demostrando que al cancelar `Pedido` sus detalles desaparecen mientras los `Producto` sobreviven.
5. **Conclusiones breves** (3 a 5 líneas).
