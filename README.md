# Food Delivery

Landing page estática de um serviço de entrega de comida ("Future of Food Delivery", título principal da página), feita com HTML, CSS e um pouco de JavaScript como exercício de layout.

## O que a página contém

- Barra de navegação que ganha o estilo fixo (`sticky`) ao rolar a página (`js/script.js`)
- Seção de abertura ("Future of Food Delivery")
- Seção "Nossos serviços"

## Estrutura

```text
.
├── index.html
├── assets/              # Logo, imagens e ícones
├── css/
│   ├── styles.css       # Importa os demais arquivos
│   ├── style-global.css
│   ├── variables.css
│   └── components/      # navbar, header e services
└── js/script.js
```

## Como executar

Não há dependências para instalar. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Os ícones (Boxicons e Remix Icon) e as fontes são carregados por CDN, portanto é necessário acesso à internet para exibi-los.

## Tecnologias

HTML5, CSS3 (organizado em módulos com `@import` e variáveis) e JavaScript.
