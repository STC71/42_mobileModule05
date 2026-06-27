# 🚀 Piscine Mobile - Module 05: Pro User Experience

**Bienvenido al quinto y último módulo de la Piscine Mobile de 42 Málaga.**  
En este módulo, elevamos la calidad de nuestra aplicación de diario a un nivel profesional. Nos centraremos en la experiencia de usuario (UX), la visualización avanzada de datos y el pulido final de la interfaz, integrando componentes complejos como calendarios interactivos.

---
> 🔗 **[Ir al README General de la Piscine](../README.md)** | **[📖 Guía de Aprendizaje](../FLUTTER.md)**
---

<p align="left">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/UX/UI-FF4081?style=for-the-badge&logo=adobe-xd&logoColor=white" alt="UX/UI" />
  <img src="https://img.shields.io/badge/42_Málaga-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Málaga" />
</p>

---

## 📑 Índice
- [🎯 Objetivos del Módulo](#-objetivos-del-módulo)
- [📋 Reglas Generales](#-reglas-generales)
- [🛣️ Hoja de Ruta Detallada](#️-hoja-de-ruta-detallada)
- [✅ Guía de Evaluación Exhaustiva](#-guía-de-evaluación-exhaustiva)
- [🛠️ Preparación del Entorno](#️-preparación-del-entorno)
- [✍️ Autor](#️-autor)

---

## 🎯 Objetivos del Módulo

El **Module 05** tiene como objetivo refinar y optimizar aplicaciones de gran escala. Al finalizar, serás capaz de:
1. Implementar navegación y selección mediante **Calendarios**.
2. Optimizar consultas en **NoSQL** para grandes volúmenes de datos.
3. Crear interfaces de **Dashboard** y estadísticas visuales.
4. Aplicar técnicas avanzadas de **UX/UI** para mejorar la retención del usuario.
5. Gestionar estados complejos que involucren múltiples servicios simultáneos.

---

## 📋 Reglas Generales (Subject Requirements)

*   **Calendario**: Es obligatorio el uso de una vista de calendario interactiva para navegar por las entradas.
*   **Rendimiento**: La aplicación debe ser fluida incluso con cientos de entradas en el diario.
*   **UX Pro**: Se debe prestar especial atención a los micro-detalles: animaciones, transiciones y feedback visual.
*   **Estadísticas**: El usuario debe poder ver un resumen visual de su actividad.

---

## 🛣️ Hoja de Ruta Detallada

### 🔹 [advanced_diary_app: The Pro Version](./advanced_diary_app/README.md)
*   **El Reto**: Evolucionar el diario del módulo anterior hacia una suite personal completa.
*   **Funcionalidades clave**:
    *   **Calendar View**: Integración de `table_calendar` para filtrar entradas por fecha de forma visual.
    *   **Insights**: Pantalla de estadísticas con gráficos sobre el uso del diario.
    *   **Advanced UI**: Diseño refinado, uso de temas personalizados y componentes avanzados de Material 3.
    *   **Data Optimization**: Cacheo eficiente y gestión de colecciones Firestore.
*   **Propósito**: Entregar un producto con acabado de mercado (Production-ready).

---

## ✅ Guía de Evaluación Exhaustiva (Peer-to-Peer)

### 1. Interacción con Calendario
- [ ] ¿El calendario carga correctamente y marca los días que tienen entradas?
- [ ] ¿Al seleccionar un día se filtran automáticamente las entradas mostradas?
- [ ] ¿La navegación entre meses es fluida?

### 2. Calidad UX/UI
- [ ] ¿La interfaz se siente "premium"? (Espaciados, fuentes, colores coherentes).
- [ ] ¿Existen transiciones suaves entre las pantallas de Feed, Calendario y Estadísticas?
- [ ] ¿El feedback visual (toasts, snackbars) es adecuado para las acciones del usuario?

### 3. Estadísticas e Insights
- [ ] ¿La pantalla de estadísticas muestra información relevante y veraz?
- [ ] ¿Los gráficos (si los hay) son legibles y estéticos?

### 4. Robustez Final
- [ ] ¿La app maneja correctamente la falta de permisos de cámara/galería?
- [ ] ¿Funciona correctamente tanto en modo claro como oscuro (opcional pero recomendado)?

---

## 🛠️ Preparación del Entorno

1.  **Firebase**: Se mantiene la configuración del Module 04.
2.  **Librerías Extra**: Asegúrate de tener instaladas las nuevas dependencias:
    ```bash
    flutter pub add table_calendar fl_chart
    ```
3.  **Ejecución**:
    ```bash
    flutter run
    ```

---

## ✍️ Autor

**[sternero](https://github.com/STC71)** - junio 2026

---
<p align="center">
  <b>Piscine Mobile 42 Málaga</b><br>
  <i>"Crafting excellence in every widget"</i>
</p>
