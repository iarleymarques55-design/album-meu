# 🏆 Alura Album — Copa do Mundo Tech

Álbum de figurinhas digital com as grandes personalidades da tecnologia. As páginas viram como um livro de verdade (com som de papel!), e as figurinhas são carregadas de uma API própria feita em **FastAPI**.

> Projeto desenvolvido durante a **Imersão Alura (julho de 2026)**.

---

## ✨ Funcionalidades

- 📖 **Efeito de livro real** com a biblioteca [StPageFlip](https://github.com/Nodlik/StPageFlip): arraste o canto da página para virá-la
- 🔊 **Som de virada de página** gerado em tempo real com a Web Audio API (com botão para silenciar)
- ⌨️ **Navegação** pelas setas na tela ou pelas setas ← → do teclado
- 🖼️ **Figurinhas dinâmicas**: o front busca a lista na API e "cola" cada imagem no espaço com o número correspondente
- 📱 **Layout responsivo**, com suporte a toque no celular
- 🌐 **Detecção automática de ambiente**: usa a API local quando roda na sua máquina e a API publicada no Railway quando está online

---

## 📚 Conteúdo do álbum

| Página | Seção | Figurinhas |
|---|---|---|
| Capa | Coleção Oficial | — |
| 1 | 🤖 IA — Pioneiros da Inteligência Artificial | #01 a #05 |
| 2 | 🐍 Python — Arquitetos da Simplicidade | #06 a #10 |
| 3 | 🗄️ Banco de Dados — Arquitetos de Bancos de Dados | #11 a #15 |
| 4 | 💻 Sistemas Operacionais — Arquitetos da Computação Moderna | #16 a #20 |
| 5 | 🇧🇷 Brasil — Celebridades Tech Vol. 1 | #21 a #25 |
| 6 | 🇧🇷 Brasil — Celebridades Tech Vol. 2 | #26 a #30 |
| Contracapa | — | — |

São **30 espaços** no álbum, dos quais **29 já têm figurinha** (a #30 ainda está vazia).

---

## 🛠️ Tecnologias

**Front-End**
- HTML5, CSS3 e JavaScript puro
- [StPageFlip](https://github.com/Nodlik/StPageFlip) (`page-flip@2.0.7`, via CDN)
- Web Audio API
- Google Fonts (Inter e Outfit)

**Back-End**
- Python 3
- [FastAPI](https://fastapi.tiangolo.com/)
- [Uvicorn](https://www.uvicorn.org/)
- Deploy no [Railway](https://railway.app)

---

## 📂 Estrutura do projeto

```text
album-meu/
├── Back-End/
│   ├── figurinhas/        # Imagens das figurinhas (01-alan-turing.jpg, 02-john-mccarthy.jpg...)
│   ├── main.py            # API FastAPI
│   ├── requirements.txt   # Dependências Python
│   └── README.md          # Documentação detalhada da API
└── Front-End/
    ├── index.html         # Estrutura do álbum (capa, páginas e espaços das figurinhas)
    ├── style.css          # Visual do álbum
    └── app.js             # Virada de páginas, som e integração com a API
```

---

## 🚀 Como rodar localmente

### 1. Back-End (API)

```bash
cd Back-End

# Crie e ative o ambiente virtual
python -m venv .venv
source .venv/bin/activate        # macOS / Linux / Git Bash
# .venv\Scripts\Activate.ps1     # Windows (PowerShell)

# Instale as dependências e suba o servidor
pip install -r requirements.txt
uvicorn main:app --reload
```

A API vai responder em **http://127.0.0.1:8000** (a documentação interativa fica em `/docs`).

### 2. Front-End

Com a API rodando, basta abrir o arquivo `Front-End/index.html` no navegador.

Se preferir servir por um servidor local:

```bash
cd Front-End
python -m http.server 5500
```

E acesse **http://localhost:5500**.

> Rodando em `localhost`, `127.0.0.1` ou abrindo o arquivo direto, o front usa automaticamente a API local (`http://127.0.0.1:8000`). Em qualquer outro endereço, usa a API do Railway.

---

## 📡 Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/figurinhas` | Lista todas as figurinhas (`id`, `nome`, `categoria`, `imagem_url`) |
| `GET` | `/figurinhas/{id}/imagem` | Retorna a imagem da figurinha com o `id` informado (404 se não existir) |

Exemplo de resposta de `GET /figurinhas`:

```json
[
  { "id": 1, "nome": "Alan Turing", "categoria": "IA", "imagem_url": "/figurinhas/1/imagem" },
  { "id": 2, "nome": "John McCarthy", "categoria": "IA", "imagem_url": "/figurinhas/2/imagem" }
]
```

---

## ➕ Como adicionar uma figurinha

1. Coloque a imagem em `Back-End/figurinhas/` começando pelo número com dois dígitos, por exemplo `30-nome.jpg`.
2. Em `Back-End/main.py`, adicione (ou descomente) a entrada correspondente na lista `figurinhas`:
   ```python
   {"id": 30, "nome": "Nome", "categoria": "Tecnologia", "imagem_url": "/figurinhas/30/imagem"},
   ```
3. Confira se existe um espaço com o mesmo número (`#30`) no `Front-End/index.html`.

A API encontra o arquivo pelo prefixo numérico, então a extensão pode ser `.jpg`, `.jpeg`, `.png`, `.webp` ou `.avif`. Use apenas **um arquivo por número**.

---

## ☁️ Deploy

A API está publicada no Railway. Para fazer o seu próprio deploy:

1. Crie um projeto no Railway a partir deste repositório e defina **`Back-End`** como diretório raiz do serviço.
2. Configure o **Start Command**:
   ```bash
   uvicorn main:app --host 0.0.0.0 --port $PORT
   ```
3. Gere um domínio público e atualize a constante `API_BASE_URL` em `Front-End/app.js` com a nova URL.

O front-end é estático e pode ser hospedado em qualquer serviço como GitHub Pages, Netlify ou Vercel.

---

## 👤 Autor

Feito por **Iarley Marques** durante a Imersão Alura.
