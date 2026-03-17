# Lumosly ✦

**Sistema de Gestão Acadêmica** — Academic Management System for university professors and departments.

![Lumosly](https://img.shields.io/badge/Lumosly-Academic%20System-6b87ff?style=for-the-badge&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

---

## ✨ Features

- **Dashboard** — Customizable widget-based overview with dark/light mode
- **Alunos (Students)** — Advanced data grid with inline note editing, frozen columns, and student profiles
- **Notas (Grades)** — Full grade management with weighted formula (60/30/10 for Imágenes, 60+4×10% for Tecnología)
- **Comissões de Práticos** — Commission management with secure PIN-based student transfer, emergency redistribution, and parcialito quick-entry
- **Cronograma de Classes** — Interactive class schedule with docente profiles and content drawer
- **PAC de Estudos** — Embedded PDF viewer for the Analytical Program
- **Ajudantes de Cátedra** — Teaching assistant management with repaso scheduling
- **Alunos em Monitoramento** — At-risk student tracking and intervention system

## 🎨 Design System

- **Brand font:** Sora 800 with gradient wordmark
- **Body font:** DM Sans
- **Color system:** CSS variables for seamless dark/light mode transitions
- **Responsive:** Desktop sidebar → mobile hamburger menu + bottom navigation

## 🚀 Getting Started

Open `index.html` in any modern browser — no build step required.

```bash
git clone https://github.com/gabrielsecc0/lumosly.git
cd lumosly
open index.html
```

## 🧮 Grade Formula

### Área de Imágenes
```
∑ Imágenes = (Avg Teóricas × 0.60) + (Avg Prácticas × 0.30) + (Avg Parcialitos × 0.10)
```

### Área de Tecnología
```
∑ Tecnología = (Teórica × 0.60) + (TP1 + TP2 + TP3 + TP4) × 0.10
```

### Nota Final de Cursado
```
Final = (∑ Imágenes + ∑ Tecnología) / 2
```

> ⚠️ Alert threshold: Teórica < 4 or Final < 5 triggers student monitoring flag.

## 📁 Project Structure

```
lumosly/
├── index.html          # Main application entry point
├── README.md           # This file
├── LICENSE             # MIT License
└── assets/
    └── (future static assets)
```

## 🔐 Security Features

- **PIN-protected student transfers** — Requires coordinator authorization code
- **Emergency redistribution** — Archived commissions auto-redistribute students equally

## 🛠 Tech Stack

- Vanilla HTML / CSS / JavaScript (no framework dependencies)
- Google Fonts: Sora, Playfair Display, DM Sans
- CSS custom properties for full theme support

---

*Gerado via Lumosly · Sistema de Gestão Acadêmica*
