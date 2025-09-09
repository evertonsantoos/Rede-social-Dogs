<div align="center">

# 🐕 Dogs Social Network

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react&logoColor=white)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-4.4.5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**Uma plataforma social moderna para compartilhamento de fotos de cães**

[🌐 **Demo Online**](https://rede-social-dogs.vercel.app) • [🚀 **Deploy**](#-deploy)

---

</div>

## 📋 Índice

- [🎯 Visão Geral](#-visão-geral)
- [✨ Funcionalidades](#-funcionalidades)
- [🛠️ Stack Tecnológica](#️-stack-tecnológica)
- [⚡ Início Rápido](#-início-rápido)
- [🏗️ Arquitetura](#️-arquitetura)
- [🚀 Deploy](#-deploy)

---

## 🎯 Visão Geral

O **Dogs Social Network** é uma aplicação web moderna que conecta amantes de cães através de uma plataforma social intuitiva. Desenvolvido com as mais recentes tecnologias React, oferece uma experiência fluida para compartilhamento, descoberta e interação com fotos de pets.

### 🎨 Características Principais

- **Interface Moderna**: Design limpo e responsivo com foco na experiência do usuário
- **Performance Otimizada**: Carregamento rápido com lazy loading e otimizações de bundle
- **Segurança Robusta**: Autenticação JWT com validação de tokens e rotas protegidas
- **Escalabilidade**: Arquitetura modular preparada para crescimento

---

## ✨ Funcionalidades

<table>
<tr>
<td width="50%">

### 🔐 **Autenticação & Usuários**

- ✅ Cadastro com validação em tempo real
- ✅ Login seguro com JWT
- ✅ Recuperação de senha via email
- ✅ Perfis personalizados
- ✅ Logout automático por inatividade

</td>
<td width="50%">

### 📸 **Gestão de Conteúdo**

- ✅ Upload de fotos com preview
- ✅ Metadados detalhados (nome, peso, idade)
- ✅ Galeria pessoal organizada
- ✅ Exclusão segura de conteúdo
- ✅ Validação de formatos de arquivo

</td>
</tr>
<tr>
<td width="50%">

### 💬 **Interação Social**

- ✅ Sistema de comentários em tempo real
- ✅ Feed público com scroll infinito
- ✅ Perfis públicos navegáveis
- ✅ Modal de visualização otimizado
- ✅ Notificações de interações

</td>
<td width="50%">

### 📊 **Analytics & Insights**

- ✅ Contador de visualizações
- ✅ Gráficos interativos com Victory
- ✅ Estatísticas detalhadas do usuário
- ✅ Métricas de engajamento
- ✅ Dashboard personalizado

</td>
</tr>
</table>

---

## 🛠️ Stack Tecnológica

<div align="center">

### Frontend Core

![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4.4.5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Roteamento & Estado

![React Router](https://img.shields.io/badge/React_Router-6.8.1-CA4245?style=for-the-badge&logo=react-router&logoColor=white)
![Context API](https://img.shields.io/badge/Context_API-React-61DAFB?style=for-the-badge&logo=react&logoColor=white)

### Estilização & UX

![CSS Modules](https://img.shields.io/badge/CSS_Modules-000000?style=for-the-badge&logo=css3&logoColor=white)
![Victory](https://img.shields.io/badge/Victory-36.6.8-FF6B6B?style=for-the-badge&logo=chart.js&logoColor=white)

### Deploy & DevOps

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

</div>

---

## ⚡ Início Rápido

### 📋 Pré-requisitos

- **Node.js** ≥ 16.0.0
- **NPM** ≥ 8.0.0 ou **Yarn** ≥ 1.22.0

### 🚀 Instalação

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/dogs.git
cd dogs

# 2. Instale as dependências
npm install
# ou
yarn install

# 3. Inicie o servidor de desenvolvimento
npm run dev
# ou
yarn dev

# 4. Acesse a aplicação
open http://localhost:5173
```

### 📜 Scripts Disponíveis

```bash
npm run dev      # 🚀 Servidor de desenvolvimento
npm run build    # 🏗️ Build de produção
npm run preview  # 👀 Preview do build
npm run lint     # 🔍 Análise de código
```

---

## 🏗️ Arquitetura

```
src/
├── 📁 Components/              # Componentes React
│   ├── 📁 Feed/               # Sistema de feed
│   ├── 📁 Forms/              # Componentes de formulário
│   ├── 📁 Helper/             # Componentes auxiliares
│   ├── 📁 Login/              # Sistema de autenticação
│   ├── 📁 Photo/              # Gestão de fotos
│   └── 📁 User/               # Perfil do usuário
├── 📁 Hooks/                  # Hooks personalizados
│   ├── useFetch.jsx           # Requisições HTTP
│   ├── useForms.jsx           # Gerenciamento de formulários
│   └── useMedia.jsx           # Media queries responsivas
├── 📁 Assets/                 # Recursos estáticos
├── 📄 api.jsx                 # Configuração da API
├── 📄 UserContext.jsx         # Context de autenticação
└── 📄 App.jsx                 # Componente raiz
```

---

## 🚀 Deploy

### 🌐 Vercel (Recomendado)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/seu-usuario/dogs)

```bash
# Deploy automático
npx vercel --prod

# Ou conecte seu repositório GitHub na Vercel
```

### ☁️ Outras Plataformas

- **Netlify**: Conecte o repositório GitHub
- **AWS S3 + CloudFront**: Upload do build estático
- **Heroku**: Deploy com buildpack do Node.js

---

<div align="center">

[⬆ Voltar ao topo](#-dogs-social-network)

</div>
