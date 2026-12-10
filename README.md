# Portfólio Pessoal — Arthur Batista Lage e Silva

Portfólio estático publicado com **GitHub Pages**, desenvolvido como Projeto
Integrador Final do curso de Git e GitHub.

## Descrição

Este projeto apresenta de forma simples e objetiva quem sou, minha formação e
meus projetos. A página é escrita em HTML semântico e estilizada com CSS
externo, sem frameworks ou dependências de build.

Além do resultado visual, o repositório serve como registro prático de um
fluxo de trabalho colaborativo: issues, branches, commits no padrão
Conventional Commits e Pull Requests mesclados na branch `main`.

## Tecnologias

- **HTML5** — estrutura e conteúdo da página
- **CSS3** — layout, cores e tipografia
- **Git** — controle de versão e histórico de mudanças
- **GitHub** — hospedagem, Issues e Pull Requests
- **GitHub CLI (`gh`)** — criação de Issues e PRs pela linha de comando
- **GitHub Pages** — publicação estática do site

## Estrutura de pastas

```text
gh-portifolio/
├── .gitignore      # arquivos ignorados pelo Git
├── README.md       # documentação do projeto
├── reflexao.md     # reflexão individual sobre o aprendizado
├── index.html      # página principal do portfólio
└── style.css       # folha de estilos externa
```

## Como usar

### Pré-requisitos

- Um navegador web moderno
- Opcional: Python 3, caso prefira servir os arquivos localmente

### Executando localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/arthur-lage/gh-portifolio.git
   ```

2. Entre na pasta do projeto:

   ```bash
   cd gh-portifolio
   ```

3. Abra o arquivo `index.html` no navegador. Como alternativa, inicie um
   servidor local:

   ```bash
   python -m http.server 8000
   ```

4. Acesse `http://localhost:8000` no navegador.

Não há etapas de instalação de dependências nem de build: o projeto é
totalmente estático.

## Site publicado

A versão publicada com GitHub Pages está disponível em:

**https://arthur-lage.github.io/gh-portifolio/**

## Autor

Arthur Batista Lage e Silva — estudante de Engenharia de Computação no
CEFET-MG.
