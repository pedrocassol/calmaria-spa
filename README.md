# Calmaria Spa

Landing page de um spa fictício, desenvolvida como projeto prático durante o curso de **HTML e CSS da Alura**, com foco na construção de interfaces e estilização utilizando Sass.

O projeto apresenta uma identidade visual voltada ao bem-estar e relaxamento, com uma interface que reúne informações sobre o espaço, serviços oferecidos e canais de contato.

## Visualização

Acesse a versão publicada do projeto: [Calmaria Spa](https://pedrocassol.github.io/calmaria-spa/)

## Tecnologias

- HTML5
- CSS3
- Sass (SCSS)
- Google Fonts

## Funcionalidades e seções

- **Página inicial:** apresentação do espaço e chamada principal.
- **Nosso espaço:** apresentação do ambiente e da proposta do spa.
- **Serviços:** cards com os tratamentos e experiências oferecidos.
- **Descontos:** área para inscrição e recebimento de novidades.
- **Contato:** formulário para comunicação com o estabelecimento.

## Recursos de desenvolvimento

- Organização e modularização dos arquivos SCSS.
- Variáveis para cores, fontes e gradientes.
- Mixins e reaproveitamento de estilos.
- Aninhamento de seletores.
- Uso de `@use` e `@extend`.
- Estruturação dos estilos por componentes.

## Estrutura do projeto

```text
calmaria-spa/
├── assets/
│   └── imagens e recursos visuais
├── styles/
│   ├── abstract/
│   │   ├── _mixins.scss
│   │   ├── _root.scss
│   │   └── _variaveis.scss
│   ├── components/
│   │   ├── _header.scss
│   │   ├── _nosso-espaco.scss
│   │   ├── _servicos.scss
│   │   ├── _desconto.scss
│   │   ├── _contatos.scss
│   │   └── _footer.scss
│   ├── styles.scss
│   └── styles.css
├── index.html
├── package.json
└── package-lock.json
```

## Como executar

Clone o repositório:

```bash
git clone https://github.com/pedrocassol/calmaria-spa.git
```

Entre na pasta do projeto:

```bash
cd calmaria-spa
```

Instale as dependências:

```bash
npm install
```

Execute o compilador Sass em modo de observação:

```bash
npx sass --watch styles/styles.scss:styles/styles.css
```

Com a compilação ativa, abra o `index.html` utilizando um servidor local.
