# ⬡ Antigravity — Dashboard Comercial

> Panel de control B2B para gestión de compradores internacionales de carbón.

![Version](https://img.shields.io/badge/versión-2.0-00e676?style=flat-square)
![Stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JavaScript-00b4d8?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-listo%20para%20conectar-ffc107?style=flat-square)

---

## 🚀 Demo rápida

Abre `index.html` directamente en tu navegador — funciona sin servidor.

---

## ✨ Funcionalidades

| Módulo | Descripción |
|--------|-------------|
| **KPI Cards** | 4 indicadores animados: Compradores, Volumen, Promedio, Estratégicos |
| **Gráfico Donut** | Distribución Térmico vs Metalúrgico (SVG puro) |
| **Gráfico de Barras** | Top 5 compradores por volumen |
| **Tabla interactiva** | Ordenamiento por columna (↑↓ al hacer clic) |
| **Mini-barras de volumen** | Comparación visual por fila en la columna Cantidad |
| **Filtros** | Todos / Térmico / Metalúrgico / 🔥 Estratégicos |
| **Búsqueda** | Búsqueda en tiempo real por nombre, país, producto o puerto |
| **Exportar CSV** | Descarga todos los datos con BOM para Excel en español |
| **Badges de frecuencia** | Color-coded: Verde=Mensual · Azul=Bimestral · Dorado=Trimestral · Rojo=Ocasional |
| **Responsive** | Adaptado para móvil y tablet |

---

## 🔌 Conectar Firebase

En `index.html`, modifica las siguientes líneas en el `<script>`:

```javascript
const USE_FIREBASE = true;   // ← activa la conexión real

const firebaseConfig = {
  apiKey:    "tu-api-key",
  authDomain:"tu-proyecto.firebaseapp.com",
  projectId: "tu-proyecto-id",
};
```

Los datos se leerán desde la colección `compradores` en Firestore.
Estructura esperada por documento:

```json
{
  "nombre":     "Nombre del comprador",
  "pais":       "País",
  "producto":   "Termico | Metalurgico",
  "cantidad":   350000,
  "puerto":     "Nombre del puerto",
  "frecuencia": "Mensual | Bimestral | Trimestral | Ocasional"
}
```

---

## 🏗️ Estructura del proyecto

```
antigravity-dashboard-comercial/
├── index.html     # App completa (HTML + CSS + JS en un solo archivo)
└── README.md
```

---

## 🎨 Stack tecnológico

- **HTML5** semántico
- **CSS3** con variables, glassmorphism y animaciones
- **JavaScript ES2022** (módulos, async/await)
- **Google Fonts**: Inter + Outfit
- **Firebase Firestore** (opcional, integración lista)
- Sin dependencias externas · Sin frameworks · Sin build step

---

## 📦 Criterio de cliente estratégico

Un comprador se clasifica como **🔥 Estratégico** cuando su volumen es ≥ **100,000 MT**.

---

*Desarrollado con ⬡ Antigravity — 2026*
