<div align="center">
  <!-- Banner Ondulado nas cores do site (Vermelho vibrante #dc2626 -> #991b1b) -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:991b1b,50:dc2626,100:ef4444&height=200&section=header&text=Mayckon%20Duarte&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=DESENVOLVEDOR%20FULL%20STACK&descSize=16&descAlignY=58&animation=fadeIn" width="100%" />

  <!-- Sua foto de perfil puxada do repositório/site (ajuste o caminho se a pasta assets estiver na raiz) -->
  <a href="https://mayckondev.vercel.app" target="_blank">
    <img src="https://github.com/duartexwz/duartexwz/raw/main/perfil-site.jpg" width="130" height="130" alt="Mayckon Duarte" style="border-radius: 50%;" />
  </a>

  <h3>Modernidade por fora, eficiência por dentro 🚀</h3>
  <p>
    Foco na experiência do usuário, sistemas seguros e performance — transformando processos manuais em sistemas que rodam sozinhos.
  </p>

  <!-- Badges combinando com a paleta Vermelho (#dc2626), Escuro (#18181b) e Branco -->
  <p>
    <a href="https://mayckondev.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Portfólio-mayckondev.vercel.app-dc2626?style=for-the-badge&logo=vercel&logoColor=white" />
    </a>
    <img src="https://img.shields.io/badge/Python-18181b?style=for-the-badge&logo=python&logoColor=dc2626" />
    <img src="https://img.shields.io/badge/FastAPI-18181b?style=for-the-badge&logo=fastapi&logoColor=dc2626" />
    <img src="https://img.shields.io/badge/React-18181b?style=for-the-badge&logo=react&logoColor=dc2626" />
    <img src="https://img.shields.io/badge/Node.js-18181b?style=for-the-badge&logo=nodedotjs&logoColor=dc2626" />
    <img src="https://img.shields.io/badge/PostgreSQL-18181b?style=for-the-badge&logo=postgresql&logoColor=dc2626" />
  </p>
</div>



### 💻 Sobre Mim

Desenvolvedor **Backend & Full-Stack em formação**, focado em criar aplicações robustas, APIs eficientes e arquiteturas limpas. Apaixonado por resolver problemas complexos e entregar sistemas web completos — do banco de dados à interface final.

- 🔭 Atualmente desenvolvendo sistemas de **agendamento** e **plataformas e-commerce**.
- 🚀 Experiência com **Python (FastAPI)**, **Node.js (Express)**, **TypeScript** e **Docker**.
- 🧩 Integrações com **Mercado Pago**, **Cloudflare R2**, **Web Push (VAPID)** e serviços de e-mail.
- 🎓 Estudante de **Engenharia de Software**.
- 🧪 Prática de testes automatizados (pytest, Jest) e deploy com Docker/Vercel.

---

### 🛠️ Tecnologias & Ferramentas

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
   <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Mercado_Pago-009EE3?style=for-the-badge&logo=mercadopago&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare_R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</div>

---

### 🚀 Projetos em Destaque

#### 💅 [Ana Clara Nails — Sistema de Agendamento Online](https://github.com/duartexwz/anaclara-nails)
Sistema completo de agendamento para nail designer: catálogo de modelos, reserva de horário com pagamento do **sinal (50%) via Mercado Pago**, painel administrativo (agenda, clientes, mensagens, equipe) e notificações (Web Push + e-mail).

- **Stack:** React 19 + TanStack Start/Router · FastAPI + PostgreSQL (asyncpg) · Docker/Nginx · Vercel
- **Destaques:** Checkout Bricks (Pix/cartão), webhook com validação HMAC-SHA256, upload de fotos no Cloudflare R2, 243 testes pytest (sem banco)
- **Rotas:** cliente (`/catalogo`, `/agendamento`, `/meus-agendamentos`) e admin (`/admin/*`)

#### 📅 [Sistema de Reservas Institucionais — COFFITO](https://github.com/CoffitoProjects/agendamento-coffito)
Aplicação para solicitação, análise e acompanhamento de reservas de espaços institucionais do COFFITO, com fluxo público (sem login) e fluxo interno (painel, agenda, administração).

- **Stack:** FastAPI + PostgreSQL · React (Vite, JS) + Bootstrap 5 + FullCalendar · Docker
- **Destaques:** autenticação por cookie `HttpOnly` + CSRF, agenda pública para monitores, Mailpit para testes de e-mail, sidebar recolhível no padrão GPLI

#### 🩺 [Agendamento Saúde Ocupacional (Fisioterapia/TO)](https://github.com/duartexwz/agendamento-fisioterapia-coffito)
Sistema de agendamento de sessões de fisioterapia/terapia ocupacional com painel administrativo e página pública.

- **Stack:** Node.js + Express · Frontend em HTML/CSS/JS puro (sem build) · Persistência em JSON · Docker
- **Destaques:** regras de vagas/lotado, testes automatizados com Jest + Supertest, volume nomeado para persistência no Docker

#### 🛒 [JP Croco — Loja Online (E-commerce)](https://github.com/duartexwz/loja-online)
Plataforma de e-commerce completa com catálogo, carrinho, pedidos, pagamento via Mercado Pago, cálculo de frete (Correios), rastreio e painel administrativo.

- **Stack:** FastAPI + PostgreSQL · Frontend HTML/CSS/JS · Docker + Nginx
- **Destaques:** push notifications (VAPID), upload de imagens, recuperação de senha por e-mail, frete e rastreio integrados

#### 🌐 [Landing Page + Painel Admin — mayckon.dev](https://github.com/duartexwz/landingpage)
Landing page dark de alta conversão para serviços (APIs, Landing Pages, Web Apps e Automações), com formulário de orçamento e painel administrativo para edição de conteúdo.

- **Stack:** React 18 + Vite · FastAPI + PostgreSQL · Vercel (front estático + função Python)
- **Destaques:** uploads no Cloudflare R2/Vercel Blob, cache de borda, 7 tabelas com migrations idempotentes, testes pytest

#### 👨‍💻 [Portfólio Pessoal 2.0](https://github.com/duartexwz/portifolio-2.0)
Portfólio pessoal com animações (GSAP + ScrollTrigger, particles.js), carrossel de projetos com detalhes expansíveis e formulário de orçamento via WhatsApp.

- **Stack:** HTML5/CSS3/JS (ES Modules) · Nginx (Alpine) · Docker
- **Destaques:** tema escuro, layout responsivo, otimizado para deploy em container

#### 📚 [Curso Dev Web (estudos)](https://github.com/duartexwz/curso-dev-web)
Repositório de estudos e exercícios de desenvolvimento web (JavaScript, DOM, eventos, POO, arrays) e pequenos projetos práticos (ex.: página estilo Instagram).

- **Stack:** HTML/CSS/JavaScript

---
### 📫 Contato

- **GitHub:** [@duartexwz](https://github.com/duartexwz)
- **E-mail:** mayckonkennedy877@gmail.com
- **Linkedin** [@Mayckon Kennedy Santos Carvalho Duarte](https://www.linkedin.com/in/mayckon-dev/)
- **Site Oficial:** [Mayckon Dev](https://mayckondev.vercel.app)
---

> Sempre aberto a aprender, colaborar e construir sistemas cada vez mais completos. 🚀
