# 🎨 Multimodal AI Whiteboard
**Powered by OpenAI + Real-time Collaboration**

🌐 **[View Live Application](https://openai-multimodal-ai-whiteboard-web.vercel.app)**

> **Transform freeform drawings into structured artifacts. Draw shapes, collaborate in real-time, and watch AI recognize workflows, UML diagrams, and database schemas—turning sketches into Mermaid code, JSON schemas, and documentation.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-blue.svg)](https://www.typescriptlang.org/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

---

## ✨ What It Does

Multimodal AI Whiteboard is an intelligent collaborative canvas that bridges the gap between freeform drawing and structured documentation. It combines:

1. **Real-time Collaborative Canvas** — Multi-user drawing with sub-second synchronization
2. **Shape Recognition** — AI analyzes drawn patterns to identify diagram types (flowcharts, UML, ERD, workflows)
3. **Structured Output Generation** — Converts sketches into production-ready artifacts (Mermaid, JSON, Markdown)
4. **Intelligent Assistance** — AI-powered suggestions, validation, and auto-layout

All powered by real-time WebSocket synchronization and OpenAI's latest models.

---

## 🎯 Core Features

### 🎨 **Interactive Canvas**
- **Real-time State Management** — Canvas state synchronized across all users via WebSocket
- **Shape Tools** — Rectangle, Ellipse, Arrow, Text with drag, resize, and label editing
- **Touch Support** — Fully responsive with mobile-optimized touch interactions
- **Presence Indicators** — See collaborators' cursors and avatars in real-time
- **History & Snapshots** — Version control with restore capabilities

### 🤖 **AI-Powered Intelligence**
- **Pattern Recognition** — Identifies flowchart, UML, database schema, or workflow patterns
- **Artifact Generation** — Produces syntactically valid Mermaid code, structured JSON, and documentation
- **Smart Suggestions** — Context-aware shape suggestions based on diagram flow
- **Diagram Validation** — Detects structural issues and suggests improvements
- **Auto-Layout** — Intelligent node positioning for optimal readability
- **AI Chat Assistant** — Natural language interface for modifying diagrams

### 🔄 **Real-time Collaboration**
- **WebSocket Synchronization** — Sub-second latency for multi-user editing
- **Operational Transforms** — Conflict-free state merging using patch-based updates
- **Cursor Presence** — Live cursor tracking with user identification
- **Concurrent Editing** — Multiple users can draw simultaneously without conflicts

### 📊 **Structured Outputs**
- **Mermaid Diagrams** — Flowchart syntax ready for documentation
- **JSON Schemas** — Normalized graph representation with semantic metadata
- **Markdown Documentation** — Clear explanations of diagram structure and purpose
- **Live Preview** — Real-time Mermaid rendering as you draw

### 🎨 **Modern UI/UX**
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Mobile-First Design** — Responsive layout optimized for all screen sizes
- **Template Gallery** — Pre-built templates for common diagram types
- **Smooth Animations** — Delightful micro-interactions throughout
- **Accessibility** — WCAG-compliant with keyboard navigation

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19 with App Router & Server Components |
| **TypeScript** | Type-safe development with strict mode |
| **React 19.2** | Latest React features (Server Components, Actions) |
| **Konva** | High-performance 2D canvas rendering |
| **Tailwind CSS** | Utility-first styling system |
| **shadcn/ui** | Beautiful, accessible component library |
| **WebSocket** | Real-time bidirectional communication |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance async Python API |
| **OpenAI GPT-4.1-mini** | Intelligent diagram analysis & generation |
| **Pydantic v2** | Data validation & serialization |
| **WebSocket** | Real-time state synchronization |

### **Data & Infrastructure** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL database with RPC functions |
| **Upstash Redis** | WebSocket state management & caching |
| **Vercel** | Frontend hosting with edge functions |
| **Railway** | Backend API deployment |

---

## 📖 User Guide

### Getting Started

1. **Create a Board** — Click "Create Board" and give it a title
2. **Choose a Template** (Optional) — Select from pre-built diagram templates
3. **Start Drawing** — Use tools to draw shapes, connect with arrows, add labels
4. **Collaborate** — Share the board URL for real-time collaboration
5. **Generate Artifacts** — Click "Generate" to convert your drawing into structured outputs
6. **Copy & Use** — Copy Mermaid code, JSON, or documentation for your projects

### Understanding the Canvas

| Tool | Purpose |
|------|---------|
| **Select** | Move, resize, and edit shapes |
| **Rectangle** | Process boxes, entities, classes |
| **Ellipse** | Start/end nodes, decision points |
| **Arrow** | Connect shapes to show flow |
| **Text** | Add labels and annotations |

### AI Features

- **Shape Suggestions** — AI suggests next logical shapes based on your diagram
- **Diagram Validation** — Detects missing connections, isolated nodes, structural issues
- **Auto-Layout** — Intelligently arranges nodes for optimal readability
- **AI Chat** — Ask the AI to modify your diagram using natural language
- **Live Preview** — See Mermaid rendering update in real-time

### Collaboration

- **Real-time Sync** — Changes appear instantly for all collaborators
- **Presence Indicators** — See who's editing with cursor positions and avatars
- **History** — Browse and restore previous versions of your board
- **Snapshots** — Automatic version control with manual save option

---

## 🎨 Architecture Highlights

### Real-time State Management
- **WebSocket-based** synchronization with sub-second latency
- **Operational Transforms** ensure conflict-free merging
- **Patch-based updates** minimize bandwidth and enable efficient state diffing
- **Redis caching** for WebSocket room state management

### Shape Recognition & Pattern Detection
- **AI-powered analysis** identifies diagram types from drawn patterns
- **Context-aware suggestions** based on diagram flow and structure
- **Semantic understanding** of node labels and edge relationships
- **Multi-pattern support** (flowcharts, UML, ERD, workflows)

### Freeform to Structured Conversion
- **Deterministic outputs** via schema validation (Pydantic/Zod)
- **Syntactically valid** Mermaid code generation
- **Normalized JSON** representation with semantic metadata
- **Clear documentation** explaining diagram structure and purpose

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| **WebSocket Latency** | <1 second |
| **Canvas Rendering** | 60 FPS |
| **AI Generation** | 5-15 seconds |
| **Mobile Support** | ✅ Fully responsive |
| **Lighthouse Score** | 90+ |

---

## 🛡️ Security & Best Practices

- ✅ **Input Validation** — Pydantic models for all API requests
- ✅ **Rate Limiting** — Per-project rate limits via Redis
- ✅ **CORS Protection** — Configurable allowed origins
- ✅ **Environment Variables** — All secrets via env vars
- ✅ **RPC Functions** — Database access via secure RPC (no direct schema exposure)
- ✅ **Error Handling** — Graceful fallbacks throughout
- ✅ **Type Safety** — TypeScript + Pydantic for end-to-end type checking

---


## 👨‍💻 Technical Highlights

This project demonstrates proficiency in:

- **Real-time Systems** — WebSocket synchronization, operational transforms, conflict resolution
- **Canvas Rendering** — High-performance 2D graphics with Konva, touch event handling
- **State Management** — Complex canvas state with real-time synchronization across clients
- **AI Integration** — OpenAI API integration with structured outputs, prompt engineering
- **Pattern Recognition** — Converting freeform input into structured, validated outputs
- **Modern React** — Next.js 16, React 19, Server Components, TypeScript
- **Python Backend** — FastAPI, async/await, Pydantic validation
- **Database Design** — PostgreSQL with RPC functions, efficient indexing
- **Cloud Architecture** — Multi-service deployment (Vercel + Railway), Redis caching
- **Mobile Development** — Responsive design, touch optimization, safe area handling

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API for intelligent analysis
- **[Supabase](https://supabase.com/)** — PostgreSQL database & real-time infrastructure
- **[Upstash](https://upstash.com/)** — Redis for WebSocket state management
- **[Railway](https://railway.app/)** — Backend API deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting & edge functions
- **[Konva](https://konvajs.org/)** — High-performance 2D canvas library
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful, accessible components

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://openai-multimodal-ai-whiteboard-web.vercel.app

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/your-username)

</div>
