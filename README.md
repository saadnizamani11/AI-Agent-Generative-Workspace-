# 🤖 DynamicUI - AI-Agent Generative Workspace (2026-2028)

> **The Concept**: Standard SaaS forms are becoming obsolete. The future belongs to AI agents generating custom micro-interfaces in real-time based on task requirements. 

This repository implements a **Generative React Workspace** where users prompt an AI (e.g. *"I need to analyze this CSV and create a filterable bar chart"*). The system parses the AI's structural JSON response, initializes reactive state variables, compiles binding expressions, and mounts the exact panels, inputs, and SVG charts required.

It functions in both **Simulator Mode** (offline keyword matching templates) and **AI Online Mode** (querying the Gemini 2.5/3.5 API directly via a locally configured key).

---

## 🌟 Key Features

### 1. Dynamic UI Parsing Engine
- **JSON-Schema Layout Parser**: Compiles nested layout nodes, mapping them dynamically to React components.
- **Reactive State Bindings**: Resolves `$state.key` and `$data.key` references to bind inputs, tables, and charts to shared states.
- **Formula Evaluation**: Supports dynamic math computation variables using `eval(expression)` syntax (e.g. loan repayment interest calculations updating in real-time).
- **Chained Event Actions**: Executes complex instructions on input triggers or button clicks, e.g. `set(category, $event); toggle(active); alert('Updated!')`.

### 2. Supported Component Registry
- **Structural Layouts**: `Grid` (responsive grid spans), `Card` (glassmorphic boxes), `Flex`, `Spacer`, `Tabs`.
- **Data Visualization**: 
  - `BarChart`: Custom-rendered SVG bar chart supporting hover tooltips, animated heights, grid lines, and gradient fills.
  - `DonutChart`: SVG radial chart showing slice hover scaling and centered totals.
  - `Sparkline`: Mini line trends.
  - `MetricCard`: Large KPI numbers with trend indicators.
- **Interactive Controls**: `Input`, `Select`, `Slider`, `Switch`, `Button`, `DatePicker`.
- **Presentation**: `Table` (supporting client-side row sorting, text searching, status badges, and pagination), `Badge`, `Alert` banners, `Text`.

### 3. Failsafe Sandboxing
- Wraps dynamically mounted layouts in **React Error Boundaries**. If a generated expression has a syntax error or references an undefined state, it catches the crash and displays a styled compiler console box rather than breaking the workspace.

### 4. Interactive IDE Tooling
- **JSON Editor**: Modify the compiled schema blueprint manually in the editor tab and click *Apply Changes* to watch the UI compile.
- **Developer Console**: Trace state transitions, event triggers, and layout compiler warnings in a logs terminal.
- **Component Catalog**: Accordion list documenting parameters, requirements, and copy-pasteable JSON templates.

---

## ⚡ Tech Stack

- **Framework**: React 18+ (TypeScript)
- **Bundler**: Vite
- **Styling**: Vanilla CSS (Cyber-Neon Space Theme)
- **Icons**: Lucide React
- **API Client**: Google Generative AI REST Client

---

## 🚀 Installation & Local Launch

### 1. Clone the repository
```bash
git clone https://github.com/your-username/dynamic-ui-ai-agent-workspace.git
cd dynamic-ui-ai-agent-workspace
```

### 2. Install dependencies
```bash
npm install
```

### 3. Launch local dev server
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your web browser.

### 4. Build for Production
To build and verify the optimized static bundles:
```bash
npm run build
```

---

## 📝 Schema Example

The AI generates layouts matching the structure below:

```json
{
  "title": "Monthly Revenue Explorer",
  "description": "Analyze monthly revenue details with category filters",
  "state": {
    "filterCategory": "All",
    "searchQuery": ""
  },
  "data": {
    "sales": [
      { "month": "Jan", "category": "Electronics", "revenue": 14200 },
      { "month": "Feb", "category": "Electronics", "revenue": 16500 },
      { "month": "Jan", "category": "Apparel", "revenue": 8900 }
    ]
  },
  "layout": {
    "type": "Grid",
    "props": { "columns": 12, "gap": 5 },
    "children": [
      {
        "type": "Card",
        "props": { "title": "Filters", "icon": "Filter", "gridSpan": 4 },
        "children": [
          {
            "type": "Select",
            "props": {
              "label": "Category",
              "value": "$state.filterCategory",
              "options": ["All", "Electronics", "Apparel"],
              "onChange": "set(filterCategory, $event)"
            }
          }
        ]
      },
      {
        "type": "Card",
        "props": { "title": "Chart", "icon": "BarChart3", "gridSpan": 8 },
        "children": [
          {
            "type": "BarChart",
            "props": {
              "data": "$data.sales",
              "filter": "row => $state.filterCategory === 'All' || row.category === $state.filterCategory",
              "xAxis": "month",
              "yAxis": "revenue"
            }
          }
        ]
      }
    ]
  }
}
```

---

## 🔐 Gemini API Connection

To use arbitrary prompts:
1. Click **Connect Key** in the top right header.
2. Enter your **Gemini API Key**.
3. Select the model (e.g. `gemini-2.5-flash`).
4. Click **Save Configuration**.

*Note: Your API key is stored 100% locally in your browser's `localStorage` and sent directly to Google API endpoints. If no key is configured, the agent matches keywords in your prompts to run offline simulation layouts.*
