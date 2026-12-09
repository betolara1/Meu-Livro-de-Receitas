<div align="center">

# 📖 Meu Livro de Receitas

**Livro de receitas na web (Next.js + MongoDB) e no celular (React Native + Firebase), com cadastro de receita a partir de uma foto usando IA (Gemini).**

[![CI](https://github.com/betolara1/Meu-Livro-de-Receitas/actions/workflows/ci.yml/badge.svg)](https://github.com/betolara1/Meu-Livro-de-Receitas/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native_+_Expo-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_+_shadcn/ui-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

---

## 📌 Sobre o projeto

Receitas ficam espalhadas em caderno, print de conversa e site salvo nos favoritos. Este projeto junta tudo num só lugar, em duas frentes:

- **Web (Next.js 15):** cadastro, busca por nome, categoria e ingrediente, favoritos e tema claro/escuro, com a API no próprio Next.js (*Route Handlers*) e banco **MongoDB**.
- **Mobile (React Native + Expo):** app com login (e-mail, Google), receitas no **Firebase Firestore**, **5 idiomas** e o recurso principal: **tirar foto de uma receita** (livro, caderno, embalagem) e a **IA do Gemini preencher título, ingredientes e modo de preparo** sozinha.

---

## 📸 Demonstração

> 📷 *Prints da web e do app em breve.*

---

## ✨ Funcionalidades

**Web**
- CRUD de receitas.
- Busca por texto com filtros de categoria, dificuldade e tags.
- Favoritos e categorias.
- Layout responsivo com shadcn/ui, *skeletons* de carregamento e tema escuro.

**Mobile**
- Login com e-mail e senha ou Google (Firebase Auth), cadastro e recuperação de senha.
- **Receita por foto:** a imagem vai para o Gemini 2.0 Flash, que devolve um JSON com os campos da receita.
- Português, inglês, espanhol, francês e alemão (i18next).
- Favoritos, busca e configurações.

---

## 🏗️ Arquitetura

```mermaid
graph LR
    subgraph Web
        UI[Next.js 15<br/>App Router + shadcn/ui] --> API[Route Handlers<br/>/api/recipes · categories · favorites]
        API --> M[(MongoDB)]
    end
    subgraph Mobile
        APP[React Native + Expo] --> AUTH[Firebase Auth]
        APP --> FS[(Firestore)]
        APP -->|foto em base64| G[Gemini 2.0 Flash]
        G -->|JSON da receita| APP
    end
```

| Decisão | Por quê |
|---|---|
| **API dentro do Next.js** | Front e back num só deploy, com tipagem compartilhada |
| **Firebase no mobile** | Login social e sincronização sem manter servidor próprio para o app |
| **IA devolvendo JSON estruturado** | A resposta do Gemini preenche o formulário direto, e o usuário só revisa |

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Web | Next.js 15 · React 19 · TypeScript · Tailwind CSS · shadcn/ui |
| Banco (web) | MongoDB |
| Mobile | React Native 0.79 · Expo 53 · React Navigation · i18next |
| Backend do app | Firebase Auth · Firestore |
| IA | Google Gemini 2.0 Flash |
| Testes / CI | Vitest · Testing Library · GitHub Actions (lint + testes) |
| Infra | Docker |

---

## 🚀 Como executar

### Web

```bash
git clone https://github.com/betolara1/Meu-Livro-de-Receitas.git
cd Meu-Livro-de-Receitas
```

Node 20+ e um MongoDB rodando (local ou Atlas):

```bash
npm install --legacy-peer-deps
echo "MONGODB_URI=mongodb://localhost:27017" > .env.local
echo "DB_NAME=livro_receitas" >> .env.local
npm run dev                          # http://localhost:3000
```

Mais detalhes, inclusive MongoDB Atlas: [README-MONGODB.md](README-MONGODB.md).

### Mobile

```bash
cd mobile
npm install
# crie mobile/.env com EXPO_PUBLIC_GEMINI_API_KEY=<sua chave> e configure o Firebase em src/config/firebase.ts
npx expo start
```

Guia completo: [MOBILE_MIGRATION_GUIDE.md](MOBILE_MIGRATION_GUIDE.md).

---

## 📡 API (web)

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/recipes?search=&category=&difficulty=&tags=` | Lista com filtros |
| POST | `/api/recipes` | Cria uma receita |
| GET · PUT · DELETE | `/api/recipes/{id}` | Detalhe, edição e exclusão |
| GET · POST · DELETE | `/api/categories` | Categorias |
| GET · POST | `/api/favorites` | Favoritos |
| POST | `/api/init` | Cria as coleções e dados iniciais |

---

## 🧪 Testes e CI

Vitest e Testing Library para o componente `RecipeCard` e os utilitários. O GitHub Actions roda **lint e testes** em cada push.

```bash
npm test
```

---

## 📂 Estrutura

```
├── app/                 # páginas (App Router) e API (app/api)
├── components/          # componentes da web e shadcn/ui
├── lib/                 # conexão com o MongoDB e utilitários
├── tests/               # Vitest
└── mobile/
    └── src/
        ├── screens/     # Home, Busca, Favoritos, Criar/Editar, Login…
        ├── services/    # Firebase, autenticação, Gemini
        ├── locales/     # pt, en, es, fr, de
        └── navigation/
```

---

## 🗺️ Próximos passos

- [ ] Prints e GIF da receita por foto neste README
- [ ] Autenticação na versão web
- [ ] Receita por foto também na web
- [ ] Testes do app mobile
- [ ] Atualizar o `docker-compose.yml` para MongoDB (ainda sobe MySQL, da versão anterior)

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)
