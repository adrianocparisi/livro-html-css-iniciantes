# Iniciante: Desenvolvimento Web com HTML5 e CSS3

> **Repositório oficial de exemplos, arquivos-base e projetos integradores** do livro  
> ***Iniciante: Desenvolvimento Web com HTML5 e CSS3 — Guia prático e aprofundado de estruturação semântica, estilização profissional e layouts responsivos na era da Inteligência Artificial***  
> Autor: **Adriano Cavalcanti Parisi** (1ª Edição • Brasil, 2027)

---

## Como usar este repositório

### 1. Clonar o repositório para sua máquina

Conforme a **Abertura (seção 0.4)** do livro, abra o terminal e execute:

```bash
git clone https://github.com/adrianocparisi/livro-html-css-iniciantes.git
cd livro-html-css-iniciantes
code .
```

Para buscar atualizações futuras:

```bash
git pull
```

### 2. Executar localmente no VS Code

1. Instale as **5 extensões essenciais** da Abertura (seção 0.2): *Live Server*, *Prettier*, *Auto Rename Tag*, *Color Highlight* e *HTML CSS Support*.
2. (Opcional) Utilize o modelo de configuração em [`config/settings.json`](config/settings.json).
3. Clique com o botão direito em [`index.html`](index.html) (ou no arquivo de qualquer capítulo/projeto) e escolha **Open with Live Server**.

---

## Estrutura Completa do Repositório

```text
livro-html-css-iniciantes/
├── index.html                  # Portal de navegação de todos os capítulos e projetos (compatível com GitHub Pages)
├── modelo.html                 # Estrutura base HTML5 para testes rápidos (Abertura 0.5)
├── template.css                # Boilerplate profissional CSS3 com @layer e Dark Mode (Cap. 18)
├── config/
│   └── settings.json           # Configuração recomendada do VS Code (Abertura 0.3)
│
├── cap01/                      # Cap. 1 — Inteligência Artificial no Desenvolvimento Web
├── cap02/                      # Cap. 2 — Fundamentos do HTML5, SEO, Open Graph e favicon.svg
├── cap03/                      # Cap. 3 — Semântica, Landmarks e Acessibilidade (ARIA)
├── cap04/                      # Cap. 4 — Textos, Hierarquia, Listas (<dl>) e Entidades HTML
├── cap05/                      # Cap. 5 — Hiperlinks, URLs, Subpastas, Breadcrumb e Download PDF
├── cap06/                      # Cap. 6 — Mídia Moderna (<picture>, WebP, <video>, .vtt e Bootstrap Icons)
├── cap07/                      # Cap. 7 — Tabelas Acessíveis e Gráfico de Gantt (colspan)
├── cap08/                      # Cap. 8 — Formulários Seguros (POST), Regex e <datalist>
│
├── autoprime/                  # Projeto A (Caps. 9 e 19) — AutoPrime Veículos (Manual — 5 páginas + CSS)
│   ├── index.html
│   ├── quem_somos.html
│   ├── quero_comprar.html
│   ├── quero_vender.html
│   ├── contato.html
│   └── css/estilo.css
│
├── oficina/                    # Projeto B (Caps. 9 e 19) — Oficina TechMotors ERP (Com IA + Prompts — 4 páginas + CSS)
│   ├── index.html
│   ├── principal.html
│   ├── gestao.html
│   ├── cadastro.html
│   └── css/estilo.css
│
├── cap10/                      # Cap. 10 — CSSOM, Especificidade, Herança e @layer
├── cap11/                      # Cap. 11 — Cores WCAG, Unidades, clamp() e Múltiplos Fundos
├── cap12/                      # Cap. 12 — Bordas, Sombras, Links LVHA, :focus-visible e accent-color
├── cap13/                      # Cap. 13 — Seletores (:is, :where, :has), :root e Dark Mode
├── cap14/                      # Cap. 14 — Box Model, flow-root, position: sticky e overflow: clip
├── cap15/                      # Cap. 15 — Layouts com Flexbox (1D) e CSS Grid (2D)
├── cap16/                      # Cap. 16 — Design Responsivo Mobile-First e Container Queries (@container)
├── cap17/                      # Cap. 17 — Animações 60fps (GPU) e Arquitetura BEM
├── cap18/                      # Cap. 18 — Template Profissional (template.css) na prática
│
├── landing-manual/             # Projeto C (Cap. 19.2) — Landing Page Profissional (Manual)
│   ├── index.html
│   └── css/estilo.css
│
└── portfolio-ia/               # Projeto D (Cap. 19.3) — Portfólio Dev Bento Grid + Dark Mode (Com IA)
    ├── index.html
    └── css/estilo.css
```

---

## Projetos Integradores

| Projeto | Capítulos | Abordagem | Pasta | Destaques Técnicos |
| :--- | :---: | :---: | :--- | :--- |
| **AutoPrime Veículos** | 9 e 19 | 100% Manual | [`autoprime/`](autoprime/index.html) | 5 páginas HTML5 semânticas, cards em Grid, tabela de estoque, formulários `POST`, OpenStreetMap e CSS responsivo. |
| **Oficina TechMotors** | 9 e 19 | IA + Prompts | [`oficina/`](oficina/index.html) | Sistema ERP didático com login, painel principal, tabela de Ordens de Serviço (`tfoot` com `colspan`) e cadastro de OS. |
| **Landing Page DevStart** | 19.2 | 100% Manual | [`landing-manual/`](landing-manual/index.html) | Arquitetura `@layer`, `clamp()`, Hero com gradiente, planos em metodologia BEM e animações a 60fps. |
| **Portfólio Bento Grid** | 19.3 | IA + Prompts | [`portfolio-ia/`](portfolio-ia/index.html) | Grade assimétrica Bento Grid 2D, Dark Mode automático/manual com contraste WCAG AA e `@container`. |

---

## Validação e Boas Práticas

Todos os exemplos deste repositório seguem os padrões ensinados no livro:

- **HTML5 válido** (`<!DOCTYPE html>`, `lang="pt-BR"`, `charset="UTF-8"`, `viewport`, um único `<main>` por página).
- **Acessibilidade (A11y / WCAG 2.2):** landmarks semânticos, `<label for>` vinculados, `scope` em tabelas, `alt` em imagens, `aria-hidden="true"` em ícones decorativos e `:focus-visible`.
- **Nomenclatura compatível com Linux:** arquivos e pastas em minúsculas, sem espaços e sem acentos.
- **Segurança:** `method="POST"` em formulários sensíveis e `rel="noopener noreferrer"` em links externos com `target="_blank"`.

Valide sempre suas próprias alterações em: [https://validator.w3.org/](https://validator.w3.org/)

---

## Licença

Os códigos-fonte deste repositório são disponibilizados sob a licença **MIT** ([`LICENSE`](LICENSE)) para fins de estudo, prática e uso educacional. O texto integral da obra *Iniciante: Desenvolvimento Web com HTML5 e CSS3* possui direitos autorais reservados ao autor.
