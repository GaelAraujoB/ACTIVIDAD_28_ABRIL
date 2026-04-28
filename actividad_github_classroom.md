# Actividad: Propuesta de Práctica Temática Mini (Enfoque en Documentación)

## 1) Título de la práctica
**Diseña tu propio título temático** para una práctica pequeña. Debe ser claro y específico.

Ejemplos de títulos:
- **Mini Toolkit en ARM64**
- **Asistente de Estudio en Terminal**
- **Reporteador de Información del Sistema**
- **Organizador de Archivos**
- **Juego de Aprendizaje en Línea de Comandos**

---

## 2) Descripción general
En esta actividad vas a **diseñar una propuesta de proyecto pequeño** que pueda desarrollarse en poco tiempo y con herramientas sencillas.

Tu propuesta debe usar **un lenguaje principal** (elige solo uno):
- **ARM64 Assembly**
- **C**
- **Python**
- **Bash**

> **Nota importante:** si eliges **ARM64 Assembly**, limita el alcance a programas muy pequeños (por ejemplo: operaciones básicas, manejo simple de cadenas o utilidades mínimas de terminal).

La prioridad de la actividad es:
1. **Documentar la idea**
2. **Justificar su utilidad**
3. **Planear la estructura del repositorio**
4. **Definir pruebas básicas**

Antes de escribir mucho código, debes tener una propuesta clara, viable y bien explicada.

---

## 3) Entregables del estudiante
Tu repositorio debe incluir como mínimo:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Elementos opcionales (si decides incluir implementación mínima):
- `src/`
- `scripts/`
- `tests/`

---

## 4) Estructura recomendada del repositorio
Usa esta estructura base como guía:

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

---

## 5) Contenido sugerido por archivo

### `README.md`
Incluye:
- Nombre del proyecto
- Lenguaje principal elegido
- Resumen de 5 a 8 líneas
- Estado del proyecto (propuesta / prototipo)
- Instrucciones básicas para ejecutar (si ya existe código)

### `docs/propuesta.md`
Debe responder:
- ¿Qué problema o necesidad resuelve tu práctica?
- ¿Quién la usaría?
- ¿Qué hará y qué **no** hará? (alcance y límites)
- ¿Por qué es viable en una práctica pequeña?

### `docs/caso_de_uso.md`
Describe un escenario realista:
- Contexto del usuario
- Entrada esperada
- Proceso general
- Salida esperada

### `docs/estructura_repositorio.md`
Explica:
- Carpetas y archivos propuestos
- Función de cada carpeta
- Flujo básico de trabajo del repositorio

### `docs/plan_de_pruebas.md`
Define pruebas simples y medibles:
- Casos normales
- Casos límite
- Formato de evidencia (capturas, salida de terminal, checklist)

---

## 6) Reglas de alcance técnico
Para mantener la práctica accesible con herramientas gratuitas (Codex u otras IA con límites):

- El proyecto debe ser **pequeño**.
- Evita arquitecturas complejas.
- No uses frameworks grandes.
- No uses APIs pagadas.
- No uses bases de datos, nube ni contenedores.
- Evita dependencias difíciles de instalar.
- Prioriza ejecución local en terminal.

---

## 7) Criterios de evaluación (rúbrica sugerida)
Calificación total: **100 puntos**

- **Claridad de la propuesta (25 pts):** objetivo bien definido, concreto y entendible.
- **Caso de uso (20 pts):** escenario coherente, útil y realista.
- **Estructura del repositorio (20 pts):** organización limpia y justificable.
- **Plan de pruebas (20 pts):** casos suficientes para validar comportamiento.
- **Viabilidad técnica (15 pts):** alcance pequeño, implementable sin complejidad innecesaria.

---

## 8) Plantilla breve para llenar (por el estudiante)
Copia y completa este bloque en `docs/propuesta.md`:

```markdown
# Propuesta de práctica temática

## Título del proyecto
[Escribe un título claro]

## Lenguaje principal
[ARM64 Assembly | C | Python | Bash]

## Problema que resuelve
[Describe el problema en 1–2 párrafos]

## Usuario objetivo
[¿Quién lo usaría y en qué contexto?]

## Funcionalidades mínimas (MVP)
1. [Función 1]
2. [Función 2]
3. [Función 3]

## Alcance y límites
- Sí incluye: [...]
- No incluye: [...]

## Justificación técnica
[Explica por qué es viable como proyecto pequeño]
```

---

## 9) Recomendaciones finales
- Comienza por los documentos de `docs/` y después programa lo mínimo necesario.
- Si implementas código, procura que sea demostrable con 1 o 2 comandos.
- Mantén el enfoque en la calidad de la propuesta y la claridad de la documentación.
- Entre más claro expliques decisiones y límites, mejor será tu evaluación.

---

## 10) Entrega
Publica tu repositorio en GitHub Classroom con todos los archivos solicitados.

Si incluyes implementación, agrega evidencia de ejecución en el `README.md` (salida de terminal o capturas).
