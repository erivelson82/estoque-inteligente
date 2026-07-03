# 📦 Estoque Inteligente - Sistema de Controle de Inventário

Um sistema completo de gestão de estoque com **API REST**, **banco de dados PostgreSQL**, **autenticação JWT** e **interface web responsiva**.

## 🎯 Características

- ✅ Dashboard com KPIs e gráficos em tempo real
- ✅ Gestão de produtos com categorias e fornecedores
- ✅ Controle de entradas, saídas e consumo
- ✅ Sugestões inteligentes de compra
- ✅ Planejamento semanal de hortifruti
- ✅ Orçamento e análise de gastos
- ✅ Inventário físico com reconciliação
- ✅ Relatórios em PDF
- ✅ Modo escuro
- ✅ API REST documentada
- ✅ Autenticação multi-usuário
- ✅ Docker & Docker Compose

## 🏗️ Arquitetura

```
estoque-inteligente/
├── backend/              # API Node.js + Express
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── utils/
│   │   └── index.js
│   ├── migrations/
│   ├── tests/
│   ├── .env.example
│   ├── Dockerfile
│   └── package.json
├── frontend/             # Interface web
│   ├── public/
│   │   ├── index.html
│   │   ├── css/
│   │   └── js/
│   └── Dockerfile
├── docker-compose.yml
├── .github/workflows/    # CI/CD
└── docs/
```

## 🚀 Quick Start com Docker

### Pré-requisitos
- Docker & Docker Compose instalados

### Iniciar o projeto

```bash
# Clonar repositório
git clone https://github.com/erivelson82/estoque-inteligente.git
cd estoque-inteligente

# Iniciar serviços
docker-compose up -d

# A aplicação estará disponível em:
# Frontend: http://localhost:3000
# Backend API: http://localhost:3001
# PostgreSQL: localhost:5432
```

## 🔧 Desenvolvimento Local

### Backend

```bash
cd backend

# Instalar dependências
npm install

# Criar arquivo .env
cp .env.example .env

# Executar migrations
npm run migrate

# Iniciar servidor
npm run dev
```

### Frontend

```bash
cd frontend

# Abrir em navegador
# Sem build necessário - servir estaticamente ou usar live-server
npx live-server public/
```

## 📚 API Endpoints

### Autenticação
- `POST /api/auth/register` - Registrar novo usuário
- `POST /api/auth/login` - Fazer login
- `POST /api/auth/refresh` - Renovar token

### Produtos
- `GET /api/produtos` - Listar todos
- `POST /api/produtos` - Criar novo
- `GET /api/produtos/:id` - Obter detalhes
- `PUT /api/produtos/:id` - Atualizar
- `DELETE /api/produtos/:id` - Deletar

### Entradas
- `GET /api/entradas` - Listar compras
- `POST /api/entradas` - Registrar nova compra
- `PUT /api/entradas/:id` - Atualizar
- `DELETE /api/entradas/:id` - Deletar

### Saídas
- `GET /api/saidas` - Listar saídas
- `POST /api/saidas` - Registrar nova saída

### Dashboard
- `GET /api/dashboard` - Dados do dashboard
- `GET /api/dashboard/gastos-mensais` - Gastos por mês

### Compras
- `GET /api/compras/sugestoes` - Sugestões de compra inteligente
- `GET /api/compras/hortifruti?pessoas=2&dias=7` - Planejamento de hortifruti

### Relatórios
- `GET /api/relatorios/estoque` - Relatório de estoque
- `GET /api/relatorios/consumo` - Análise de consumo

## 🔐 Autenticação

Todos os endpoints (exceto `/auth`) requerem token JWT no header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

## 📊 Variáveis de Ambiente

```env
# Backend
NODE_ENV=development
PORT=3001
DATABASE_URL=postgresql://user:password@localhost:5432/estoque_db
JWT_SECRET=sua_chave_secreta_muito_forte_aqui
JWT_EXPIRES_IN=7d

# Frontend
REACT_APP_API_URL=http://localhost:3001
```

## 🗄️ Banco de Dados

Schema PostgreSQL:
- **usuarios** - Usuários do sistema
- **produtos** - Catálogo de produtos
- **categorias** - Categorias de produtos
- **entradas** - Histórico de compras
- **saidas** - Histórico de saídas/consumo
- **inventarios** - Reconciliações de estoque
- **auditoria** - Log de todas as operações

## 🧪 Testes

```bash
cd backend

# Executar testes
npm test

# Com cobertura
npm run test:coverage
```

## 🐳 Docker Compose Services

```yaml
- postgres: PostgreSQL 15
- backend: Node.js API (porta 3001)
- frontend: Nginx + HTML (porta 3000)
- pgAdmin: Interface PostgreSQL (porta 5050)
```

## 📈 Roadmap

- [ ] Integração com WhatsApp para notificações
- [ ] Importação de dados via CSV/Excel
- [ ] Integração com fornecedores
- [ ] App mobile (React Native)
- [ ] Relatórios avançados com BI
- [ ] Previsão com IA (consumo futuro)
- [ ] Integração com sistema financeiro

## 📝 Licença

MIT

## 👨‍💻 Autor

Erivelson82

## 📧 Suporte

Para dúvidas ou bugs, abra uma issue no GitHub.

---

**Desenvolvido com ❤️**
