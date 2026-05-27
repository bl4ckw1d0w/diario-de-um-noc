# 🚀 Diário de um NOC — Project Roadmap

> Roadmap oficial de desenvolvimento do projeto.

---

# 📦 FASE 1 — Fundação do Projeto

## Objetivo
Criar a base técnica do projeto.

---

## Tasks

### Setup inicial
- [ ] Criar projeto Next.js
- [ ] Configurar TypeScript
- [ ] Configurar TailwindCSS
- [ ] Configurar ESLint
- [ ] Configurar Prettier

### Dependências
- [ ] Instalar shadcn/ui
- [ ] Instalar lucide-react
- [ ] Instalar framer-motion
- [ ] Instalar gray-matter
- [ ] Instalar next-mdx-remote

### Estrutura
- [ ] Criar estrutura de pastas
- [ ] Configurar aliases
- [ ] Configurar globals.css

---

## 🌿 Branch

```bash
feature/project-foundation
```

---

## 📝 Commit

```bash
feat: setup initial project foundation
```

---

# 🧠 FASE 2 — Arquitetura

## Objetivo
Definir arquitetura escalável.

---

## Tasks

### Estrutura
- [ ] Criar app router structure
- [ ] Criar pasta components
- [ ] Criar pasta content
- [ ] Criar pasta lib
- [ ] Criar pasta hooks
- [ ] Criar pasta types

### Utilitários
- [ ] Criar parser MDX
- [ ] Criar slug generator
- [ ] Criar reading time helper
- [ ] Criar date formatter

### Tipagens
- [ ] Criar type Post
- [ ] Criar type Incident
- [ ] Criar type Category

---

## 🌿 Branch

```bash
feature/project-architecture
```

---

## 📝 Commit

```bash
feat: create scalable project architecture
```

---

# 🎨 FASE 3 — Design System

## Objetivo
Criar identidade visual oficial.

---

## Tasks

### Branding
- [ ] Definir paleta
- [ ] Definir tipografia
- [ ] Criar glow effects
- [ ] Criar shadows
- [ ] Criar radius system

### Componentes UI
- [ ] Button
- [ ] Card
- [ ] Badge
- [ ] Input
- [ ] Separator

### Componentes custom
- [ ] IncidentCard
- [ ] Timeline
- [ ] TerminalBlock
- [ ] SeverityBadge

---

## 🌿 Branch

```bash
feature/design-system
```

---

## 📝 Commit

```bash
feat: create design system and ui components
```

---

# 🏠 FASE 4 — Homepage

## Objetivo
Construir landing page principal.

---

## Tasks

### Hero
- [ ] Headline
- [ ] Subheadline
- [ ] CTA
- [ ] Glow background

### Navegação
- [ ] Navbar
- [ ] Footer
- [ ] Mobile menu

### Conteúdo
- [ ] Latest posts
- [ ] Sidebar
- [ ] Categories
- [ ] Status NOC

---

## 🌿 Branch

```bash
feature/homepage
```

---

## 📝 Commit

```bash
feat: build homepage layout
```

---

# 📚 FASE 5 — Sistema de Artigos

## Objetivo
Criar engine principal do blog.

---

## Tasks

### MDX
- [ ] Configurar MDX
- [ ] Parsing frontmatter
- [ ] Dynamic routes

### Artigos
- [ ] Article header
- [ ] Timeline
- [ ] Terminal blocks
- [ ] Tags
- [ ] Related posts

### Features
- [ ] Reading progress
- [ ] Table of contents
- [ ] Syntax highlight

---

## 🌿 Branch

```bash
feature/article-system
```

---

## 📝 Commit

```bash
feat: create article rendering system
```

---

# 🔍 FASE 6 — Busca e Navegação

## Objetivo
Melhorar experiência de navegação.

---

## Tasks

### Busca
- [ ] Busca por título
- [ ] Busca por tags
- [ ] Busca por categoria

### Navegação
- [ ] Paginação
- [ ] Infinite scroll
- [ ] Breadcrumbs

---

## 🌿 Branch

```bash
feature/search-navigation
```

---

## 📝 Commit

```bash
feat: implement search and navigation
```

---

# ⚡ FASE 7 — Performance

## Objetivo
Melhorar performance e SEO.

---

## Tasks

### SEO
- [ ] Metadata dinâmica
- [ ] Open Graph
- [ ] Sitemap
- [ ] Robots.txt

### Performance
- [ ] Lazy loading
- [ ] Dynamic imports
- [ ] Image optimization

---

## 🌿 Branch

```bash
feature/performance-seo
```

---

## 📝 Commit

```bash
feat: optimize seo and performance
```

---

# 🌐 FASE 8 — Deploy

## Objetivo
Publicar projeto.

---

## Tasks

### Deploy
- [ ] Configurar Vercel
- [ ] Configurar domínio
- [ ] Configurar HTTPS

### Ambiente
- [ ] Variáveis ambiente
- [ ] Production build
- [ ] Analytics

---

## 🌿 Branch

```bash
feature/deployment
```

---

## 📝 Commit

```bash
feat: configure production deployment
```

---

# 📖 FASE 9 — Documentação

## Objetivo
Documentar engenharia do projeto.

---

## Tasks

### Docs
- [ ] README.md
- [ ] architecture.md
- [ ] article-structure.md
- [ ] design-system.md
- [ ] deployment.md

---

## 🌿 Branch

```bash
feature/documentation
```

---

## 📝 Commit

```bash
docs: add project documentation
```

---

# 🔥 FASE 10 — Features Premium

## Objetivo
Adicionar features avançadas.

---

## Tasks

### Interatividade
- [ ] Dark/light mode
- [ ] Terminal animado
- [ ] Loading screen
- [ ] Fake realtime metrics

### NOC Experience
- [ ] Timeline visual
- [ ] RCA section
- [ ] SLA badges
- [ ] Incident status

---

## 🌿 Branch

```bash
feature/premium-features
```

---

## 📝 Commit

```bash
feat: add premium noc experience features
```

---

# 🧠 FASE 11 — Conteúdo Inicial

## Objetivo
Adicionar primeiros relatos técnicos.

---

## Tasks

### Wi-Fi
- [ ] Mesh instável
- [ ] Interferência
- [ ] Roaming ruim

### PPPoE
- [ ] VLAN duplicada
- [ ] Autenticação falhando

### Backbone
- [ ] Broadcast storm
- [ ] Loop de rede

### Cliente
- [ ] Internet lenta
- [ ] ONU bridge

---

## 🌿 Branch

```bash
feature/initial-content
```

---

## 📝 Commit

```bash
content: add initial technical incident posts
```

---

# 🚀 FASE 12 — Evolução Futura

## Objetivo
Transformar em plataforma completa.

---

## Tasks

- [ ] Dashboard admin
- [ ] CMS próprio
- [ ] Comentários
- [ ] RSS feed
- [ ] Newsletter
- [ ] API própria
- [ ] Integração Notion
- [ ] Dashboard Grafana fake

---

## 🌿 Branch

```bash
feature/platform-evolution
```

---

## 📝 Commit

```bash
feat: start platform evolution features
```

---

# ✅ Meta da v1

A versão 1 precisa ter:

- [ ] Homepage completa
- [ ] Sistema de artigos
- [ ] Responsividade
- [ ] SEO
- [ ] Dark mode
- [ ] 5 artigos publicados
- [ ] Deploy online

---

# 🏁 Objetivo Final

Criar:
- blog técnico,
- portfólio,
- storytelling operacional,
- knowledge base,
- identidade profissional de NOC/infra/dev.
