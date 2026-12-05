# UniConab — Protótipo Interativo e Portfólio da Jornada do Cursista

Protótipo interativo conceitual e kit de pranchas editoriais desenvolvidos por **Thalisson Cruz** para conectar, em uma jornada ponta a ponta, as três peças criadas para o curso on-line **Mercados de Carbono, Energias Renováveis e Agricultura Familiar** (UniConab).

## O que este repositório reúne

1. **Protótipo Interativo na raiz (`/`)** — `index.html` + `moodle-encontro-1.html`
   - **Etapa 1 · Divulgação no Instagram (Mobile):** simulação de feed em smartphone exibindo o banner oficial (`1080 × 1080 px`) com botão **Saiba mais** e perfil simulado `@uniconab_oficial`.
   - **Etapa 2 · Login do Curso (Mobile → Desktop):** página de acesso na identidade visual UniConab com credenciais demonstrativas preenchidas para teste em 1 clique. Ao clicar em **Acessar o curso**, a simulação migra automaticamente de **Smartphone** para **Desktop**.
   - **Etapa 3 · Pop-up Obrigatório do Guia do Cursista (Desktop):** diálogo modal nativo (`<dialog>`) exibido antes de qualquer interação no Moodle, com navegação pelas **3 páginas reais** do PDF A4 (`assets/ThalissonCruz_guia.pdf`), ampliação e download direto.
   - **Etapa 4 · Encontro 1 no Moodle (Desktop):** ambiente de aprendizagem interativo (`1366 × 768 px` responsivo) com trilha orientada de 1 a 5, acompanhamento dinâmico de progresso (`40%`), índice retrátil do curso e reabertura do Guia do Cursista.

2. **Vitrine e Pranchas para Portfólio (`/portfolio/`)** — `portfolio/index.html`
   - Galeria editorial com ampliação em lightbox e download individual de **5 pranchas PNG em alta resolução (`1920 × 1080 px`, 16:9)** prontas para Behance, LinkedIn, Notion ou site pessoal.

> **Aviso de simulação e marca:** este repositório apresenta um **protótipo conceitual interativo**, não o ambiente Moodle em produção. Em conformidade com as regras do briefing, não utiliza o logotipo oficial da Conab — mantém o espaço reservado **`LOGO`** em todas as telas e pranchas.

---

## Como subir para o GitHub e publicar no GitHub Pages

Este projeto é **100% estático** (HTML, CSS e JavaScript puros, sem build e sem dependências externas).

### 1. Subir pelo terminal (ou GitHub Desktop)

Dentro desta pasta no seu computador:

```bash
git init
git add .
git commit -m "feat: adiciona protótipo interativo e pranchas UniConab"
git branch -M main
git remote add origin https://github.com/<SEU-USUARIO>/<NOME-DO-REPO>.git
git push -u origin main
```

*(Se preferir usar o **GitHub Desktop**, basta ir em **File → Add Local Repository**, selecionar esta pasta e clicar em **Publish repository**.)*

### 2. Ativar o GitHub Pages

1. No repositório no GitHub, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
4. Em poucos instantes o projeto ficará publicado em:
   - **Protótipo interativo:** `https://<seu-usuario>.github.io/<nome-do-repo>/`
   - **Vitrine de mockups / portfólio:** `https://<seu-usuario>.github.io/<nome-do-repo>/portfolio/`

### Atalhos diretos por URL (no protótipo)

- `?etapa=1` — Divulgação no Instagram (Mobile)
- `?etapa=2` — Tela de login (Mobile)
- `?etapa=3` — Pop-up do Guia do Cursista (Desktop)
- `?etapa=4` — Encontro 1 no Moodle (Desktop)

---

## Estrutura de arquivos

```text
uniconab-jornada-prototipo/
├── .gitignore
├── .nojekyll                           # Publicação estática direta no GitHub Pages
├── README.md
├── index.html                          # Protótipo interativo (Mobile → Desktop)
├── moodle-encontro-1.html              # Sala interativa do Encontro 1 no Moodle
├── assets/
│   ├── ThalissonCruz_banner.png        # Peça 1 — Banner (1080×1080)
│   ├── ThalissonCruz_tela-curso.png    # Peça 2 — Tela do curso (1366×768)
│   ├── ThalissonCruz_guia.pdf          # Peça 3 — Guia do Cursista (A4, 3 páginas)
│   ├── guia-pagina-1.jpg               # Página 1 — Capa
│   ├── guia-pagina-2.jpg               # Página 2 — O curso
│   ├── guia-pagina-3.jpg               # Página 3 — Como participar
│   ├── bg-encontro-motion.svg          # Cabeçalho vetorial animado do Moodle
│   ├── bg-encontro-estatico.svg        # Alternativa estática (prefers-reduced-motion)
│   ├── linhas-territorio-suave.svg     # Grafismo orgânico de território
│   └── linhas-territorio-claro.svg     # Grafismo orgânico claro
└── portfolio/
    ├── index.html                      # Vitrine editorial de portfólio + texto do case
    ├── assets/
    │   └── linhas-territorio-claro.svg
    └── pranchas/
        ├── 01-capa-jornada-completa.png
        ├── 02-mobile-descoberta-e-login.png
        ├── 03-desktop-onboarding-guia.png
        ├── 04-desktop-moodle-encontro-1.png
        └── 05-fluxo-arquitetura-4-etapas.png
```

## Créditos das imagens

- **Painéis solares em campo verde (Banner e Capa do Guia):** Kelly / Pexels (`pexels.com/pt-br/foto/natureza-campo-area-construcao-4320473/`)
- **Agricultura familiar (Página 2 do Guia):** Kindel Media / Pexels (`pexels.com/pt-br/foto/7457504/`)
- **Curvas topográficas, ícones e grafismos de aerogeradores:** ilustrações vetoriais autorais.
