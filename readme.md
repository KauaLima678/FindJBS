# FindJBS - Buscador de Vagas Inteligente

**FindJBS** é uma aplicação web moderna que permite buscar vagas de emprego de forma inteligente e intuitiva, utilizando web scraping em tempo real do Gupy e oferecendo filtros avançados com visualização em mapa geográfico.

---

## 📚 Sobre Este Projeto

> ⚠️ **Este projeto foi desenvolvido com fins de estudo e aprendizado.** O objetivo é explorar e compreender novos conceitos e tecnologias, não necessariamente produzir uma solução totalmente estável e otimizada para produção.

> 🗺️ **Nota sobre o Mapa:** O componente de mapa interativo ainda está em desenvolvimento e **não funciona 100%**. Algumas funcionalidades podem apresentar comportamentos inesperados ou limitações. Este é um dos aspectos do projeto sendo aprimorado.

---

## 🎯 Função

Facilitar a busca por oportunidades de trabalho, permitindo que os usuários filtrem vagas por:
- 📝 **Cargo** - Buscar por posição/função
- 🏢 **Empresa** - Filtrar por empresa específica
- 💼 **Modelo de Trabalho** - Presencial, Remoto ou Híbrido
- 📍 **Localização** - Visualizar vagas no mapa
- 🔄 **Ordenação** - Mais recentes, mais relevantes, etc.

---

## ⚙️ Como Funciona

### Arquitetura

O FindJBS funciona com uma arquitetura **cliente-servidor**:

**Frontend (React.js):**
- Interface interativa desenvolvida em React 18
- Mapa interativo usando Leaflet para visualização geográfica de vagas
- Sistema de filtros em tempo real
- Requisições HTTP para a API backend via Axios

**Backend (Node.js + Express):**
- API REST que processa requisições de busca
- **Web Scraper** com Puppeteer que:
  - Acessa o portal Gupy (https://portal.gupy.io/)
  - Busca vagas conforme os critérios do usuário
  - Realiza paginação automática para carregar múltiplas vagas
  - Extrai informações: título, empresa, localização, modelo de trabalho e logo
  - Retorna os dados em formato JSON

### Fluxo de Operação

1. Usuário insere filtros no frontend (cargo, empresa, modelo de trabalho)
2. Frontend envia requisição para a API backend
3. Backend ativa o Puppeteer para fazer scraping do Gupy
4. Scraper coleta vagas e as estrutura em JSON
5. Backend retorna dados para o frontend
6. Frontend exibe vagas e as posiciona no mapa

---

## 🚀 Começando

### Pré-requisitos

- [Node.js](https://nodejs.org/en/) (versão 20 ou superior recomendada)
- [npm](https://www.npmjs.com/) ou [Yarn](https://yarnpkg.com/)

### Instalação

Siga os passos abaixo para configurar o projeto em sua máquina:

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/KauaLima678/FindJBS.git FindJBS
   cd FindJBS
   ```

2. **Instale as dependências do Frontend:**

   ```bash
   npm install
   ```

3. **Instale as dependências do Backend:**

   ```bash
   cd Back
   npm install
   cd ..
   ```

4. **Inicie o Backend (em um terminal):**

   ```bash
   cd Back
   npm run dev
   ```

5. **Inicie o Frontend (em outro terminal):**

   ```bash
   npm start
   ```

A aplicação estará disponível em [http://localhost:3000](http://localhost:3000) e a API em [http://localhost:3001](http://localhost:3001).

---

## 🛠️ Tecnologias Utilizadas

### Frontend
| Tecnologia | Versão | Função |
|-----------|--------|--------|
| **React.js** | 18.0.0 | Framework JavaScript para UI |
| **React DOM** | 18.0.0 | Renderização de componentes |
| **Leaflet** | 1.9.4 | Biblioteca de mapas interativos |
| **React Leaflet** | 4.2.1 | Integração Leaflet + React |
| **Axios** | 1.12.2 | Cliente HTTP para requisições |
| **React Icons** | 5.5.0 | Ícones SVG reutilizáveis |
| **Styled Components** | 6.1.19 | CSS-in-JS para estilização |
| **ScrollReveal** | 4.0.9 | Animações de scroll |

### Backend
| Tecnologia | Versão | Função |
|-----------|--------|--------|
| **Express** | 5.1.0 | Framework web para Node.js |
| **Puppeteer** | 24.22.3 | Web scraping e automação |
| **Axios** | 1.12.2 | Cliente HTTP |
| **CORS** | 2.8.5 | Compartilhamento de recursos |
| **QS** | 6.14.0 | Parser de query strings |
| **Nodemon** | 3.1.10 | Reload automático em desenvolvimento |

---

## 📁 Estrutura do Projeto

```
FindJBS/
├── src/                    # Frontend React
│   ├── components/         # Componentes reutilizáveis
│   │   ├── Dropdown/       # Filtros dropdown
│   │   ├── MapSelector/    # Seletor de mapa
│   │   └── Spinner/        # Componente de carregamento
│   ├── App.jsx             # Componente principal
│   ├── App.css             # Estilos globais
│   └── index.js            # Ponto de entrada
├── Back/                   # Backend Node.js
│   ├── index.js            # Servidor Express
│   ├── scraper.js          # Lógica de web scraping
│   └── package.json        # Dependências backend
├── public/                 # Arquivos estáticos
│   └── index.html          # HTML base
├── package.json            # Dependências frontend
└── readme.md               # Este arquivo
```

## 📁 Estrutura do Projeto

A estrutura básica do projeto é a seguinte:

```
base-react/
├── public/
│   └── index.html         # Arquivo HTML principal
├── src/
│   ├── components/        # Componentes reutilizáveis
│   │   └── ComponenteExemplo/
│   │      └── index.jsx
│   ├── App.jsx             # Componente principal da aplicação
│   ├── index.js           # Ponto de entrada da aplicação
├── .gitignore             # Arquivos/pastas ignorados pelo Git
├── package.json           # Configurações do projeto e dependências
└── README.md              # Este arquivo de documentação
```

## 🤝 Contribuição

Contribuições são muito bem-vindas! Se você deseja sugerir melhorias, corrigir algum bug ou adicionar novos recursos, sinta-se à vontade para abrir uma issue ou enviar um pull request.

