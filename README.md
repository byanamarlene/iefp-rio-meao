IDENTIFICAÇÃO

- Nome: Ana Marlene Tavares da Silva
- Turma: 26.0043 - UX_UI
- Projeto: Redesign do website IEFP Rio Meão
- Website publicado: https://byanamarlene.github.io/iefp-rio-meao/
- Repositório: https://github.com/byanamarlene/iefp-rio-meao/tree/main

DESCRIÇÃO DO PROJETO

Este projeto foi desenvolvido no âmbito da formação de UX/UI e consiste
numa proposta de reformulação do website do IEFP Rio Meão.
A homepage nacional do IEFP serviu como referência para os conteúdos e
serviços apresentados. A proposta reorganiza a informação e cria uma
identidade visual própria, adaptada a computador e telemóvel.
O objetivo é facilitar a consulta da oferta formativa, o acesso às notícias
e eventos e a localização dos contactos do centro.

CONCEITO VISUAL

A identidade visual utiliza verde-escuro, verde-bandeira, verde-claro
e verde pastel, associados à imagem do IEFP.
O verde-escuro enquadra o cabeçalho e a apresentação inicial. O verde-bandeira
destaca ações e datas. O verde pastel separa painéis e caixas de informação.
As superfícies claras e os espaçamentos ajudam a organizar a leitura.
As fotografias ajudam a apresentar o centro e a ilustrar as áreas de
formação. A imagem principal tem um recorte diagonal para dar dinamismo
à abertura.
As fotografias ilustrativas de bancos de imagens estão identificadas
como tal.

ORGANIZAÇÃO DOS CONTEÚDOS

A página do website inclui:
- Cabeçalho fixo com identificação, menu e controlo do modo noturno.
- Apresentação inicial com fotografia e botões de ação.
- Secção Sobre o centro, com missão, objetivos e imagens.
- Explicação dos passos para explorar a oferta formativa.
- Quatro formações com filtros por área e detalhes expansíveis.
- Notícias com ligação às publicações oficiais.
- Eventos com imagens, datas e informação adicional.
- Acesso às estatísticas oficiais do IEFP.
- Localização com morada, mapa e coordenadas.
- Contactos organizados em caixas.
- Redes sociais do IEFP.
- Formulário de demonstração.
- Rodapé com autoria, ligações úteis e identificação do projeto académico.

TECNOLOGIAS USADAS

- HTML
- CSS
- Bootstrap
- GitHub
- GitHub Pages

UTILIZAÇÃO DE BOOTSTRAP

O Bootstrap foi utilizado principalmente na organização responsiva dos
conteúdos e no formulário.
Algumas das classes utilizadas:
- `container`: Limita a largura do conteúdo e cria margens laterais. 
- `row` e `col`: Organizam os conteúdos na grelha. 
- `row-cols-1`: Apresenta um cartão por linha em ecrãs pequenos. 
- `row-cols-md-2: Apresenta dois cartões por linha a partir de 768 px. 
- `row-cols-xl-4: Apresenta quatro cartões por linha a partir de 1200 px. 
- `col-lg-5` e `col-lg-7`: Organizam a secção Sobre em duas colunas a partir de 992 px.
- `g-3` e `g-4`: Definem o espaçamento da grelha. 
- `form-label` e `form-control`: Aplicam estilos base às etiquetas e aos campos.

ORGANIZAÇÃO DE CONTEUDOS

- `index.html` — estrutura e conteúdos da página.
- `css/style.css` — variáveis, temas, tipografia e estilos gerais.
- `css/navegacao.css` — cabeçalho, navegação e rodapé.
- `css/seccoes.css` — apresentação inicial, secções, imagens e mapa.
- `css/componentes.css` — botões, filtros, cartões, contactos e formulário.
- `css/transicoes.css` — transições e animações.
- As folhas de estilos são ligadas diretamente no HTML

MODO DIURNO E NOTURNO

O modo diurno utiliza fundos predominantemente claros e texto escuro.
O modo noturno utiliza fundos verdes escuros, texto claro e apontamentos
em verde-claro para manter a legibilidade.
O controlo está no cabeçalho. A alternância funciona através de uma caixa
de seleção e do seletor CSS `:has()`, que altera os valores das variáveis.

PRINCIPAIS VARIÁVEIS CSS

- `--fundo`: Fundo geral da página. 
- `--superficie`: Fundo dos cartões e das caixas. 
- `--texto`: Cor principal do texto. 
- `--texto-secundario`: Cor da informação complementar. 
- `--destaque`: Cor das ligações e dos destaques. 
- `--verde`: Fundo dos botões principais. 
- `--verde-hover`: Fundo dos botões durante a interação. 
- `--sobre-verde`: Texto apresentado sobre os botões verdes. 
- `--verde-suave`: Fundo dos painéis e caixas de contacto. 
- `--contorno`: Cor das bordas e dos separadores. 
- `--verde-floresta`: Fundo do cabeçalho e da abertura. 
- `--verde-claro`: Destaques sobre fundos escuros.
- `--foco`: Indicação visual de foco. 
- `--fonte-titulos`: Tipografia dos títulos. 
- `--fonte-texto`: Tipografia do texto corrido. 
- `--raio` | Arredondamento dos elementos.

RESPONSIVIDADE E ACESSIBILIDADE

A página utiliza a grelha do Bootstrap, CSS Grid, Flexbox e media queries.
Em ecrãs pequenos, os conteúdos são reorganizados e o menu pode ser
aberto através de um controlo próprio.

FONTES DE CONTEÚDOS E RECURSOS - IEFP

- [Homepage oficial](https://www.iefp.pt/)
- [Ficha do Serviço de Formação Profissional de Rio Meão] [(https://iefponline.iefp.pt/IEFP/centros-emprego-detalhe.do?idcentro=33)](https://iefponline.iefp.pt/IEFP/centros-emprego-detalhe.do?idcentro=33)
- [Oferta formativa de Rio Meão](https://iefponline.iefp.pt/IEFP/pesquisas/search.do?cat=ofertaFormacao&ccentro=195)
- [Notícias](https://www.iefp.pt/noticias)
- [Eventos](https://www.iefp.pt/eventos)
- [Estatísticas](https://www.iefp.pt/estatisticas)

O logótipo, a fotografia oficial do centro, as imagens das notícias e os
ícones das redes sociais são carregados através de ligações ao site do IEFP.

FONTES DE CONTEÚDOS E RECURSOS - EVENTOS

- [WorldSkills Portugal Centro 2027](https://worldskillsportugal.iefp.pt/o-que-fazemos/cnp/)
- [Fotografias de arquivo da WorldSkills Portugal, edição de 2024](https://worldskills.org/media/news/portugal-holds-its-46th-national-skills-competition/)
- [Work in Portugal](https://www.iefp.pt/noticias?item=13824390)

FONTES DE CONTEÚDOS E RECURSOS - FOTOGRAFIAS ILUSTRATIVAS PEXELS

- [Programação — Jakub Zerdzicki](https://www.pexels.com/photo/close-up-of-programmer-typing-code-on-laptop-36496927/)
- [Logística — Tiger Lily](https://www.pexels.com/photo/workers-walking-along-aisle-in-warehouse-4487383/)
- [Soldadura — Ro han](https://www.pexels.com/photo/unrecognizable-welder-with-helmet-working-with-metal-block-8195876/)
- [Robótica — Freek Wolsink](https://www.pexels.com/photo/industrial-robot-arm-in-a-manufacturing-facility-34207359/)
- [Aprendizagem em sala — Alena Darmel](https://www.pexels.com/photo/students-busy-using-laptops-in-the-classroom-7742816/)
- [Trabalho em oficina — HONG SON](https://www.pexels.com/photo/man-sitting-and-working-in-workshop-27084603/)

FONTES DE CONTEÚDOS E RECURSOS - OUTROS RECURSOS

- [Google Fonts](https://fonts.google.com/) — Bricolage Grotesque e Inter.
- [Bootstrap](https://getbootstrap.com/docs/5.3/) — grelha e estilos base.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) — imagem cartográfica.

Os conteúdos e imagens externos podem ser atualizados pelas entidades
de origem. As fotografias ilustrativas estão identificadas no website.

DIFICULDADES ENCONTRADAS E SOLUÇÕES ADOTADAS

- ORGANIZAÇÃO DOS CONTEUDOS: Foi necessário reorganizar a página para apresentar primeiro o centro,
explicar como explorar a oferta e só depois mostrar os cursos.

- LEGIBILIDADE DAS DATAS DOS EVENTOS: As datas tinham pouco contraste. A solução foi utilizar texto branco
sobre um fundo verde-escuro nos dois modos.
