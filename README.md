# ProjectScope — Priority Matrix Task Manager

> Drag tasks into the right quadrant. Everything persists in your browser — no backend, no sign-up, no network required.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on_Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## ✨ Features

- **4-quadrant matrix** — Do First, Schedule, Delegate, Eliminate
- **Drag & drop** — move tasks between quadrants with pointer or keyboard
- **Persistent state** — all data lives in `localStorage`, survives page refresh
- **Cross-tab sync** — changes in one tab reflect instantly in others
- **Keyboard accessible** — full arrow-key DnD, focus rings, ARIA labels throughout
- **Responsive** — 2-column grid on desktop, single column on mobile
- **Zero runtime dependencies** — no backend, no auth, no network calls

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Drag & Drop | dnd-kit (core + sortable + utilities) |
| Build | Vite 5 |
| Deployment | Vercel |

---

## 📁 Project Structure

```
ProjectScope/
├── src/
│   ├── components/
│   │   ├── Matrix.tsx          # DndContext + 2×2 grid layout
│   │   ├── Quadrant.tsx        # Droppable container + SortableContext
│   │   ├── TaskCard.tsx        # Sortable card with drag handle
│   │   └── AddTaskForm.tsx     # Inline task creation form
│   ├── hooks/
│   │   └── useLocalStorage.ts  # Generic type-safe localStorage hook
│   ├── store/
│   │   └── useTasks.ts         # All task CRUD — single source of truth
│   ├── types/
│   │   └── index.ts            # Task, QuadrantId, QuadrantMeta types
│   ├── App.tsx                 # Shell: header, stats bar, Matrix
│   ├── main.tsx                # Entry point
│   └── index.css               # Tailwind directives + Inter font
├── public/
│   └── favicon.svg
├── index.html
├── vite.config.ts
├── tailwind.config.js
└── tsconfig.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js ≥ 18
- npm ≥ 9 (or pnpm / yarn)

### Install & run

```bash
git clone https://github.com/sugumaran-nix/ProjectScope.git
cd ProjectScope
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Production build

```bash
npm run build     # type-checks then bundles to dist/
npm run preview   # preview the production build locally
```

The `dist/` folder is a fully static site — deploy to Vercel, Netlify, GitHub Pages, or any CDN.

---

## 🧠 How It Works

### State flow

```
useLocalStorage  (localStorage sync + cross-tab)
      ↓
   useTasks      (CRUD operations, immutable updates)
      ↓
  TaskContext    (single instance at App level)
      ↓
    Matrix       (DndContext, drag lifecycle)
      ↓
  Quadrant       (SortableContext per quadrant)
      ↓
  TaskCard       (useSortable per task)
```

No external state library — `useTasks` is wrapped in a React Context called once at the `App` level.

### dnd-kit integration

| Concern | Solution |
|---|---|
| Drag activation | `PointerSensor` with 8px distance threshold (prevents accidental drags) |
| Keyboard DnD | `KeyboardSensor` + `sortableKeyboardCoordinates` |
| Collision detection | `closestCorners` — works well for multi-container grids |
| Cross-quadrant drops | `handleDragEnd` checks if `over.id` is a quadrant id or task id |
| Ghost card | `DragOverlay` renders a rotated clone outside the normal tree |

---

## 📄 License

MIT
