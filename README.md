# Guia de Recursos e Ferramentas Web

Catálogo de referência técnica contendo bibliotecas, utilitários, frameworks e serviços para engenharia de software, UI/UX, segurança, infraestrutura e performance.

<a id="sumario"></a>
## Sumário

1. [UI, Frontend e Componentes](#sec-1)
2. [OSINT, Investigação e Pesquisa](#sec-2)
3. [Roadmaps, Listas e Diretórios](#sec-3)
4. [APIs, Dados e Mocking](#sec-4)
5. [Documentação e Ferramentas para Desenvolvedores](#sec-5)
6. [Ícones, SVG e Identidade Visual](#sec-6)
7. [3D, WebGL e Experiências Visuais](#sec-7)
8. [Tipografia e Paletas de Cores](#sec-8)
9. [Acessibilidade (A11Y) e Usabilidade](#sec-9)
10. [Placeholders, Mockups e Imagens](#sec-10)
11. [HTML, SEO e Validadores Web](#sec-11)
12. [Segurança e Headers HTTP](#sec-12)
13. [Otimização de Mídias e Assets](#sec-13)
14. [Performance e Monitoramento](#sec-14)
15. [Email e Entregabilidade](#sec-15)

---

## Convenções de Acesso e Licenciamento

| Rótulo | Definição |
| :--- | :--- |
| **Open Source** | Código aberto e gratuito sob licenças reconhecidas pela OSI (MIT, Apache 2.0, BSD, etc.). |
| **Gratuito** | Acesso integral sem custos diretos, mas o serviço/código pode ser proprietário. |
| **Freemium** | Recursos essenciais gratuitos com plano pago para escalabilidade ou funções avançadas. |
| **Comercial / Pago** | Produto essencialmente comercial com foco corporativo ou acesso limitado a testes. |

> **Aviso de Propriedade Intelectual:** A classificação "Gratuito" refere-se ao acesso à ferramenta. Ativos de design, ícones de marcas registradas e bibliotecas de terceiros possuem termos de uso individuais. Sempre valide as diretrizes de licenciamento antes de integrar ativos em projetos comerciais.

---

## Recursos por Categoria

<a id="sec-1"></a>

### UI, Frontend e Componentes

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [21st.dev](https://21st.dev/) | Marketplace de blocos React/Tailwind inspirados no shadcn/ui. <br>`#react` `#tailwind` `#shadcn` `#componentes` | `Freemium` | Prototipagem e expansão rápida de UI | Licença varia por autor do componente |
| [Aceternity UI](https://ui.aceternity.com/) | Componentes com alto impacto visual e animações cinematográficas. <br>`#react` `#framer-motion` `#tailwind` | `Freemium` | Destaques visuais em landing pages tech | Núcleo livre; versão Pro disponível |
| [Ark UI](https://ark-ui.com/) | Primitivos headless e acessíveis para React, Vue e Solid. <br>`#react` `#vue` `#solid` `#headless` `#a11y` | `Open Source (MIT)` | Fundações de Design Systems acessíveis | Mantido pela equipe do Chakra UI |
| [bgjar](https://bgjar.com/) | Gerador de padrões e gradientes de fundo em formato SVG. <br>`#svg` `#backgrounds` `#gerador` | `Gratuito` | Criação ágil de fundos vetoriais | Exportação direta em SVG/CSS |
| [BootstrapMade](https://bootstrapmade.com/) | Templates HTML/Bootstrap responsivos para páginas corporativas. <br>`#bootstrap` `#templates` `#html` | `Freemium` | Landing pages estáticas estruturadas | Versões gratuitas requerem atribuição |
| [CodeMyUI](https://codemyui.com/) | Vitrine de snippets criativos de CSS/JS e interações web. <br>`#css` `#javascript` `#snippets` `#animacao` | `Gratuito` | Inspiração para microinterações e UI | Validar direitos autorais antes do reuso |
| [Cult UI](https://www.cult-ui.com/) | Componentes interativos e animados (Tailwind + Framer Motion). <br>`#react` `#tailwind` `#framer-motion` | `Open Source` | Efeitos visuais modernos estilo copy-paste | Verificar repositório individual |
| [daisyUI](https://daisyui.com/) | Plugin de classes semânticas e componentes puros para Tailwind CSS. <br>`#tailwind` `#css` `#componentes` | `Open Source (MIT)` | Aceleração de layouts sem inchaço no HTML | Versões Pro oferecem blocos extras |
| [Float UI](https://floatui.com/) | Seções e componentes modernos de UI para Tailwind e React. <br>`#tailwind` `#react` `#marketing` | `Freemium` | Landing pages e seções institucionais | Parte do catálogo é paga |
| [Flowbite](https://flowbite.com/) | Ecossistema completo de componentes Tailwind para múltiplos frameworks. <br>`#tailwind` `#react` `#vue` `#svelte` | `Freemium` | Design systems consolidados em Tailwind | Núcleo sob MIT; versão Pro paga |
| [FreeFrontend](https://freefrontend.com/) | Agregador de snippets abertos de CSS, JavaScript e animações. <br>`#css` `#snippets` `#diretorio` | `Gratuito` | Busca de padrões e efeitos visuais prontos | Curadoria de links de terceiros |
| [GetCSSScan](https://getcssscan.com/) | Catálogo de regras de estilo e componentes em CSS puro. <br>`#css` `#componentes` `#copy-paste` | `Freemium` | Extração pontual de estilos (cards, botões) | Pacotes avançados são comerciais |
| [Headless UI](https://headlessui.com/) | Primitivos de componentes completamente sem estilo e acessíveis. <br>`#react` `#vue` `#headless` `#tailwind` | `Open Source (MIT)` | Lógica interativa desacoplada de estilo | Oficial da Tailwind Labs |
| [HTML5 UP](https://html5up.net/) | Templates de sites completos em HTML5/CSS responsivos. <br>`#html` `#css` `#templates` | `Gratuito (CC BY 3.0)` | Sites estáticos rápidos e portfólios | Requer atribuição na versão grátis |
| [HyperUI](https://hyperui.dev/) | Coleção de componentes Tailwind CSS prontos para e-commerce e apps. <br>`#tailwind` `#componentes` `#ecommerce` | `Open Source (MIT)` | Interfaces comerciais limpas | Código aberto e sem necessidade de login |
| [Magic UI](https://magicui.design/) | Biblioteca de animações e layouts avançados para React e Tailwind. <br>`#react` `#tailwind` `#framer-motion` | `Freemium` | Efeitos visuais atraentes para startups | Core sob MIT; templates são pagos |
| [MerakiUI](https://merakiui.com/) | Componentes Tailwind CSS responsivos com suporte nativo a dark mode. <br>`#tailwind` `#componentes` `#dark-mode` | `Open Source (MIT)` | Telas de autenticação, cards e headers | Pronto para copiar e colar |
| [OriginKit](https://originkit.dev/) | Coleção de blocos React/Tailwind baseados no paradigma shadcn. <br>`#react` `#tailwind` `#componentes` | `Gratuito` | Construção de layouts corporativos | Verificar termos no site oficial |
| [Preline UI](https://preline.co/) | Framework de componentes e templates baseados em Tailwind CSS. <br>`#tailwind` `#componentes` `#figma` | `Freemium` | Solução completa com plugins JS integrados | Núcleo gratuito sob licença MIT |
| [React Aria](https://react-aria.adobe.com/) | Conjunto de hooks da Adobe para interfaces acessíveis e consistentes. <br>`#react` `#a11y` `#headless` `#adobe` | `Open Source (Apache-2.0)` | Aplicações corporativas com foco total em acessibilidade | Padrão robusto do ecossistema Adobe |
| [Refero Styles](https://styles.refero.design/) | Diretório de referências visuais de UI/UX e páginas reais de SaaS. <br>`#inspiracao` `#design-system` `#ui-ux` | `Gratuito` | Benchmarking visual e pesquisa de interfaces | Apenas catálogo de referência |
| [shadcn/ui](https://ui.shadcn.com/) | Coleção de componentes reutilizáveis copiados direto para a base do código. <br>`#react` `#radix` `#tailwind` `#design-system` | `Open Source (MIT)` | Base personalizável para produtos modernos | Você é dono do código incorporado |
| [Skiper UI](https://skiper-ui.com/components?source=free) | Componentes animados e microinterações modernas em React. <br>`#react` `#tailwind` `#animacao` | `Freemium` | Interações dinâmicas de interface | Separar itens livres dos itens Pro |
| [Start Bootstrap](https://startbootstrap.com/) | Temas e templates para Bootstrap (dashboards, landing pages). <br>`#bootstrap` `#templates` `#dashboard` | `Freemium` | Protótipos corporativos e painéis administrativos | Modelos gratuitos sob MIT |
| [Tailblocks](https://tailblocks.cc/) | Blocos prontos de landing pages em Tailwind para uso imediato. <br>`#tailwind` `#html` `#landing-page` | `Open Source (MIT)` | Estruturação instantânea de páginas | Exportação direta do HTML |
| [Tailwind CSS Showcase](https://tailwindcss.com/showcase) | Vitrine oficial de projetos de alto nível desenvolvidos com Tailwind. <br>`#tailwind` `#inspiracao` `#showcase` | `Gratuito` | Validação de padrões visuais em produção | Não fornece código diretamente |
| [TailwindFlex](https://tailwindflex.com/) | Repositório colaborativo de componentes gerados pela comunidade. <br>`#tailwind` `#comunidade` `#snippets` | `Gratuito` | Resolução rápida de layouts pontuais | Licenciamento sob critério do autor |
| [Uiverse](https://uiverse.io/) | Elementos de UI em CSS puro e Tailwind desenvolvidos pela comunidade. <br>`#css` `#tailwind` `#botoes` `#loaders` | `Open Source (MIT)` | Botões, loaders e inputs estilizados | Submissões de usuários |

[Voltar ao Sumário](#sumario)

---

<a id="sec-2"></a>

### OSINT, Investigação e Pesquisa

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit) | Guia completo de técnicas e ferramentas de investigação digital aberta. <br>`#osint` `#investigacao` `#jornalismo` | `Gratuito` | Metodologias de validação de fatos e mídia | Mantido por pesquisadores investigativos |
| [IntelTechniques](https://inteltechniques.com/tools/) | Motor de busca customizado e filtros de coleta de informações. <br>`#osint` `#busca` `#privacidade` | `Gratuito` | Coleta manual direcionada e segurança | Ferramentas dependem de serviços terceiros |
| [OSINT Framework](https://osintframework.com/) | Mapa mental interativo com centenas de ferramentas categorizadas. <br>`#osint` `#diretorio` `#mapa-mental` | `Gratuito` | Índice central de recursos para threat intelligence | Ferramentas listadas têm termos próprios |

[Voltar ao Sumário](#sumario)

---

<a id="sec-3"></a>

### Roadmaps, Listas e Diretórios

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [AlternativeTo](https://alternativeto.net/) | Plataforma colaborativa para busca de alternativas de softwares. <br>`#software` `#alternativas` `#open-source` | `Gratuito` | Localização de soluções abertas ou auto-hospedadas | Classificação mantida pela comunidade |
| [awesome (sindresorhus)](https://github.com/sindresorhus/awesome) | A lista curada original de listas sobre tecnologias, linguagens e tooling. <br>`#github` `#curadoria` `#ecossistema` | `Open Source (CC0)` | Descoberta ampla de recursos por stack | Padrão da comunidade de software livre |
| [Project Awesome](https://project-awesome.org/) | Interface web indexada e pesquisável para as listas Awesome do GitHub. <br>`#busca` `#listas` `#diretorio` | `Gratuito` | Pesquisa unificada em repositórios curados | Agregador de projetos de terceiros |
| [roadmap.sh](https://roadmap.sh/) | Guias visuais e interativos de evolução profissional para carreiras de TI. <br>`#carreira` `#aprendizado` `#roadmap` | `Freemium` | Planejamento de estudos de engenharia de software | Guias abertos; planos corporativos pagos |

[Voltar ao Sumário](#sumario)

---

<a id="sec-4"></a>

### APIs, Dados e Mocking

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [APILayer Marketplace](https://marketplace.apilayer.com/) | Marketplace unificado de microserviços e APIs de dados comerciais. <br>`#api` `#marketplace` `#dados` | `Freemium` | Serviços de validação, IP e taxas de câmbio | Limites de cota na camada gratuita |
| [APIs.guru](https://apis.guru/) | Diretório global de especificações de APIs abertas em OpenAPI/Swagger. <br>`#api` `#openapi` `#swagger` | `Open Source` | Análise de arquitetura e schemas de APIs reais | Excelente para geração de clientes SDK |
| [Free Public APIs](https://www.freepublicapis.com/) | Catálogo de APIs públicas categorizadas para testes e prototipagem. <br>`#api` `#gratuito` `#testes` | `Gratuito` | Integração rápida em provas de conceito | Conferir rate limits individuais |
| [Mockaroo](https://mockaroo.com/) | Gerador de dados falsos estruturados em JSON, CSV, SQL e Excel. <br>`#mock` `#dados` `#testes` `#sql` | `Freemium` | Geração de massas de testes realistas | Camada grátis limita número de linhas |
| [public-apis (GitHub)](https://github.com/public-apis/public-apis) | Uma das maiores listas mantidas pela comunidade de APIs livres no GitHub. <br>`#api` `#github` `#diretorio` | `Open Source (MIT)` | Fonte primária para testes e projetos de estudo | Checar parâmetros de CORS e autenticação |
| [Public APIs](https://publicapis.dev/) | Mecanismo de busca e catálogo com filtros para CORS, Auth e HTTPS. <br>`#api` `#busca` `#cors` | `Gratuito` | Filtragem precisa de APIs por viabilidade técnica | Metadados atualizados com frequência |
| [Postman Network](https://postman.com/explore) | Diretório de coleções e workspaces oficiais das principais APIs do mercado. <br>`#postman` `#testes-api` `#colecoes` | `Freemium` | Testes manuais e documentação viva de endpoints | Requer conta ou uso do Postman |

[Voltar ao Sumário](#sumario)

---

<a id="sec-5"></a>

### Documentação e Ferramentas para Desenvolvedores

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Cheatography](https://cheatography.com/) | Plataforma colaborativa de cheat sheets para download em PDF. <br>`#cheatsheet` `#resumo` `#referencia` | `Freemium` | Consulta rápida de comandos e atalhos | Criado por desenvolvedores da comunidade |
| [CodePen](https://codepen.io/) | Ambiente online de desenvolvimento e prototipagem rápida de front-end. <br>`#playground` `#html` `#css` `#js` | `Freemium` | Demos interativos e compartilhamento de bugs | Contas gratuitas deixam o código público |
| [CodeShack](https://codeshack.io/) | Tutoriais orientados a código e templates funcionais de backend/fullstack. <br>`#scripts` `#tutoriais` `#web` | `Gratuito` | Implementação de fluxos básicos (autenticação, CRUD) | Verificar termos de cada repositório |
| [CSS-Tricks](https://css-tricks.com/) | Publicação de referência em arquitetura e soluções para CSS e navegadores. <br>`#css` `#frontend` `#tutoriais` | `Gratuito` | Guias aprofundados sobre Flexbox, Grid e layout | Propriedade da DigitalOcean |
| [DevDocs](https://devdocs.io/) | Interface unificada, rápida e offline de documentações de tecnologia. <br>`#documentacao` `#offline` `#produtividade` | `Open Source (MIT)` | Consulta centralizada sem distrações | Suporta PWA para operação local |
| [devhints](https://devhints.io/) | Folhas de referência rápidas e focadas em sintaxe de ferramentas e linguagens. <br>`#cheatsheet` `#sintaxe` `#git` | `Open Source` | Consulta rápida via terminal/browser | Mantido no GitHub |
| [explainshell](https://explainshell.com/) | Parser visual que explica o significado de comandos shell complexos. <br>`#shell` `#linux` `#cli` | `Open Source` | Compreensão de scripts bash e flags obscuras | Baseado nas man pages oficiais |
| [Frappe](https://frappe.io/framework) | O Frappe Framework é um framework web full-stack, open-source e de baixo código (low-code) escrito em Python e JavaScript, com MariaDB como banco de dados | `Open Source (MIT)` | O Frappe Framework é ideal para o desenvolvimento rápido de aplicações de negócios complexas, focadas em dados e processos administrativos. | Mantido por [ERPNext](https://frappe.io/erpnext) e [Comunidade](https://github.com/frappe/frappe/graphs/contributors?from=6%2F20%2F2026) 
| [Learn X in Y Minutes](https://learnxinyminutes.com/) | Introduções orientadas a código para aprendizado expresso de linguagens. <br>`#tutoriais` `#sintaxe` `#aprendizado` | `Open Source` | Aquecimento em sintaxe para novas tecnologias | Código totalmente comentado |
| [MDN Web Docs](https://developer.mozilla.org/) | Documentação canônica dos padrões da plataforma Web aberta. <br>`#documentacao` `#web` `#javascript` | `Gratuito (CC BY-SA)` | Referência normativa de APIs de browser, HTML e CSS | Mantido pela Mozilla e comunidade |
| [QuickRef.ME](https://quickref.me/) | Cheatsheets modernos organizados em cartões com atalhos de sintaxe. <br>`#cheatsheet` `#design` `#referencia` | `Open Source` | Revisão ágil de comandos e regras | Interface visual limpa |
| [Regex101](https://regex101.com/) | Depurador interativo e explicativo de expressões regulares em tempo real. <br>`#regex` `#depuracao` `#testes` | `Gratuito` | Criação e depuração de Regex (PCRE, JS, Python) | Inclui gerador de testes unitários |
| [Zeal Docs](https://zealdocs.org/) | Cliente leitor de documentação offline para Linux e Windows. <br>`#documentacao` `#desktop` `#offline` | `Open Source (GPLv3)` | Programação sem conexão com a internet | Compatível com docsets do Dash |
| [FreeKitHub](https://freekithub.com/pt/) | 80 ferramentas gratuitas no navegador sem upload de arquivos: [compressor de PDF](https://freekithub.com/pt/pdf/pdf-compressor/), [compressor de imagens](https://freekithub.com/pt/image/compressor/), [tradutor em lote JSON/SRT](https://freekithub.com/pt/text/batch-translator/), QR, diff e conversor JSON/CSV. <br>`#ferramentas` `#privacidade` `#pdf` `#i18n` | `Gratuito` | Utilitários diários locais para devs e criadores em 19 idiomas | Processamento 100% local no navegador + servidor MCP (`https://freekithub.com/mcp`) |

[Voltar ao Sumário](#sumario)

---

<a id="sec-6"></a>

### Ícones, SVG e Identidade Visual

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Devicon](https://devicon.dev/) | Ícones especializados cobrindo linguagens, ferramentas e softwares. <br>`#dev` `#logos` `#icones` | `Open Source (MIT)` | Portfólios, currículos e páginas técnicas | Logos comerciais são marcas registradas |
| [Font Awesome](https://fontawesome.com/) | Conjunto canônico de ícones vetoriais com ampla adoção em frameworks. <br>`#icones` `#svg` `#font-icons` | `Freemium` | Aplicações corporativas consolidadas | Ícones gratuitos sob licença CC BY 4.0 |
| [Heroicons](https://heroicons.com/) | Ícones artesanais otimizados para encaixe visual em projetos Tailwind. <br>`#icones` `#svg` `#tailwind` | `Open Source (MIT)` | Interfaces modernas e enxutas | Criado pela equipe oficial do Tailwind |
| [Iconify](https://iconify.design/) | API e framework agnóstico agregando mais de 100 conjuntos de ícones abertos. <br>`#icones` `#api` `#agregador` | `Open Source (MIT)` | Aplicações que usam múltiplos packs de ícones | Resolve dependências unificando bundles |
| [loading.io](https://loading.io/) | Gerador de spinners, loaders e vetores animados customizáveis. <br>`#loaders` `#animacao` `#svg` | `Freemium` | Indicadores de carregamento e microinterações | Exportação gratuita com limitações |
| [Lucide](https://lucide.dev/) | Coleção consistente e mantida pela comunidade baseada no Feather Icons. <br>`#icones` `#svg` `#minimalista` | `Open Source (ISC)` | Padrão contemporâneo para aplicações SaaS | Pacotes leves disponíveis para os principais frameworks |
| [Phosphor Icons](https://phosphoricons.com/) | Família de ícones flexível com pesos e espessuras variados. <br>`#icones` `#svg` `#design-system` | `Open Source (MIT)` | Interfaces que exigem consistência visual fina | Excelente integração com Figma e código |
| [Simple Icons](https://simpleicons.org/) | Coleção com milhares de logos SVG de marcas e projetos de tecnologia. <br>`#logos` `#marcas` `#svg` | `Open Source (CC0)` | Botões de autenticação social e listagem de tecnologias | Respeitar direitos de marca dos proprietários |
| [SVGL](https://svgl.app/) | Diretório atualizado de logotipos SVG de ferramentas do ecossistema tech. <br>`#logos` `#tech` `#svg` | `Gratuito` | Apresentações e seções de "Built with" | Suporte para variantes claro e escuro |
| [Tabler Icons](https://tabler.io/) | Mais de 5.000 ícones vetoriais com foco em clareza geométrica. <br>`#icones` `#svg` `#dashboard` | `Open Source (MIT)` | Painéis administrativos e painéis de dados | Ajuste paramétrico de espessura de borda |
| [Yesicon](https://yesicon.app/) | Mecanismo de busca e indexador universal de pacotes de ícones open source. <br>`#icones` `#busca` `#agregador` | `Gratuito` | Comparação de ícones de diferentes bibliotecas | Exibe a licença de cada pack original |

[Voltar ao Sumário](#sumario)

---

<a id="sec-7"></a>

### 3D, WebGL e Experiências Visuais

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Cientos](https://cientos.tresjs.org/) | Componentes e helpers para integração com o TresJS no ecossistema Vue. <br>`#3d` `#vue` `#threejs` | `Open Source (MIT)` | Cenas tridimensionais em aplicações Vue 3 | Equivalente ao @react-three/drei |
| [Codrops Hub](https://tympanus.net/codrops/hub/) | Publicação experimental com códigos inovadores de WebGL e animações. <br>`#webgl` `#animacao` `#frontend` | `Freemium` | Criação de experiências imersivas de marketing | Tutoriais e código disponíveis abertamente |
| [model-viewer](https://modelviewer.dev/) | Web Component oficial do Google para exibição declarativa de 3D e RA. <br>`#3d` `#web-component` `#ar` | `Open Source (Apache-2.0)` | Lojas virtuais e visualização de produtos glTF | Suporte nativo para realidade aumentada |
| [React Three Fiber](https://r3f.docs.pmnd.rs/) | Renderizador declarativo em JSX para Three.js no ecossistema React. <br>`#3d` `#react` `#threejs` | `Open Source (MIT)` | Arquiteturas interativas 3D em apps React | Comunidade Poimandres ativa |
| [Spline](https://spline.design/) | Editor de design 3D baseado no navegador com exportação em tempo de execução. <br>`#3d` `#editor` `#no-code` | `Freemium` | Modelagem e exportação para web sem código complexo | Camada gratuita possui marcas d'água |
| [Three.js](https://threejs.org/) | A fundação e biblioteca padrão para renderização 3D na web com WebGL. <br>`#3d` `#webgl` `#javascript` | `Open Source (MIT)` | Desenvolvimento de gráficos 3D customizados | Base da grande maioria dos motores web |
| [Threlte](https://threlte.xyz/) | Integração declarativa de Three.js para o ecossistema Svelte. <br>`#3d` `#svelte` `#threejs` | `Open Source (MIT)` | Cenas tridimensionais reativas com SvelteKit | Excelente performance computacional |

[Voltar ao Sumário](#sumario)

---

<a id="sec-8"></a>

### Tipografia e Paletas de Cores

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Coolors](https://coolors.co/) | Gerador e explorador de esquemas cromáticos com atalhos de teclado. <br>`#cores` `#paletas` `#gerador` | `Freemium` | Definição rápida de identidade visual | Exportação em CSS, SVG, PDF e URL |
| [Fontjoy](https://fontjoy.com/) | Ferramenta com rede neural para sugerir combinações de fontes tipográficas. <br>`#tipografia` `#fontes` `#ia` | `Open Source` | Harmonia entre títulos e corpos de texto | Projeto público hospedado no GitHub |
| [Google Fonts](https://fonts.google.com/) | Catálogo global de fontes web livres para uso comercial e pessoal. <br>`#fontes` `#cdn` `#tipografia` | `Open Source (OFL)` | Tipografia web escalável com alta performance | CDN próprio com opções de download local |
| [Huemint](https://huemint.com/) | Gerador de paletas contextuais guiado por inteligência artificial. <br>`#ia` `#cores` `#design-system` | `Gratuito` | Visualização de cores aplicadas em gráficos e cartões | Algoritmo focado em contraste de UI |
| [Real Time Colors](https://www.realtimecolors.com/) | Simulador de paletas em tempo real diretamente sobre um layout modelo. <br>`#cores` `#prototipagem` `#acessibilidade` | `Freemium` | Teste de contraste e coerência antes da implementação | Evita surpresas visuais no desenvolvimento |
| [Type Scale](https://typescale.com/) | Calculadora paramétrica de escalas tipográficas modulares. <br>`#tipografia` `#css` `#escala` | `Gratuito` | Estruturação da hierarquia visual tipográfica | Exporta variáveis de CSS prontas |

[Voltar ao Sumário](#sumario)

---

<a id="sec-9"></a>

### Acessibilidade (A11Y) e Usabilidade

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Inclusive Components](https://inclusive-components.design/) | Série de estudos de caso para desenvolvimento de padrões de UI inclusivos. <br>`#a11y` `#componentes` `#artigos` | `Gratuito` | Implementação acessível de componentes complexos | Conteúdo educativo de referência |
| [The A11Y Project](https://www.a11yproject.com/) | Iniciativa mantida pela comunidade com checklist operacional de acessibilidade. <br>`#a11y` `#checklist` `#wcag` | `Open Source` | Auditoria interna e boas práticas pré-produção | Guias práticos em conformidade com WCAG |
| [WebAIM](https://webaim.org/) | Organização pioneira em acessibilidade web e criadora da extensão WAVE. <br>`#wcag` `#contraste` `#auditoria` | `Gratuito` | Verificação de contraste cromático e relatórios WCAG | Autoridade acadêmica na área |

[Voltar ao Sumário](#sumario)

---

<a id="sec-10"></a>

### Placeholders, Mockups e Imagens

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Cupcake Ipsum](https://cupcakeipsum.com/) | Gerador de texto de preenchimento descontraído com foco em confeitaria. <br>`#lorem-ipsum` `#placeholder` `#texto` | `Gratuito` | Preenchimento dinâmico de protótipos | Alternativa divertida ao latim clássico |
| [Lorem Picsum](https://picsum.photos/) | Endpoint REST para geração de fotos aleatórias e redimensionadas sob demanda. <br>`#imagens` `#placeholder` `#api` | `Open Source` | Imagens dinâmicas de teste em feeds e cards | Imagens provenientes do Unsplash |
| [Shots.so](https://shots.so/) | Utilitário online para enquadramento de capturas de tela em molduras de aparelhos. <br>`#mockup` `#screenshots` `#marketing` | `Freemium` | Criação de peças promocionais e documentação | Exporta em alta resolução |

[Voltar ao Sumário](#sumario)

---

<a id="sec-11"></a>

### HTML, SEO e Validadores Web

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Can I use](https://caniuse.com/) | Matriz global de compatibilidade de APIs web entre diferentes navegadores. <br>`#compatibilidade` `#css` `#browsers` | `Open Source (CC BY)` | Validação de adoção de novos recursos em produção | Apresenta dados reais de uso via StatCounter |
| [htmlhead.dev](https://htmlhead.dev/) | Guia definitivo para estruturação da tag `<head>` em páginas HTML. <br>`#seo` `#meta-tags` `#html` | `Open Source` | Otimização para mecanismos de busca e redes sociais | Mantido por especialistas web |
| [OpenGraph.xyz](https://www.opengraph.xyz/) | Inspetor e depurador de cartões de prévia de links sociais (OG tags). <br>`#seo` `#open-graph` `#social` | `Gratuito` | Teste visual do compartilhamento de links | Suporta Twitter Cards, LinkedIn e Facebook |
| [W3C Markup Validator](https://validator.w3.org/) | Validador sintático e semântico oficial do consórcio W3C. <br>`#w3c` `#validador` `#padroes` | `Gratuito` | Certificação de conformidade semântica de marcação | Serviço mantido pelo W3C |

[Voltar ao Sumário](#sumario)

---

<a id="sec-12"></a>

### Segurança e Headers HTTP

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [CSP Evaluator](https://csp-evaluator.withgoogle.com/) | Analisador de regras de Content Security Policy (CSP) desenvolvido pelo Google. <br>`#seguranca` `#csp` `#google` | `Open Source` | Identificação de bypasses e vulnerabilidades de XSS | Motor mantido pelo Google |
| [Security Headers](https://securityheaders.com/) | Analisador de cabeçalhos de segurança HTTP com pontuação técnica de A a F. <br>`#seguranca` `#http` `#headers` | `Gratuito` | Auditoria ágil de conformidade defensiva (HSTS, CSP) | Criado pelo pesquisador Scott Helme |
| [Snyk Vulnerability DB](https://security.snyk.io/) | Base pública de consulta a vulnerabilidades em pacotes e dependências (CVEs). <br>`#seguranca` `#cve` `#supply-chain` | `Freemium` | Verificação prévia de bibliotecas npm, PyPI e Go | Varreduras ilimitadas em repositórios abertos |

[Voltar ao Sumário](#sumario)

---

<a id="sec-13"></a>

### Otimização de Mídias e Assets

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Favicon.io](https://favicon.io/) | Gerador simplificado de pacotes de favicon por emoji, texto ou imagem. <br>`#favicon` `#assets` `#pwa` | `Gratuito` | Criação expressa de ícones de aba | Gera estrutura básica pronta |
| [RealFaviconGenerator](https://realfavicongenerator.net/) | Suíte completa para geração de pacotes multi-plataforma de favicons. <br>`#favicon` `#manifest` `#multiplataforma` | `Gratuito` | Pacote definitivo de ícones para iOS, Android e Windows | Cria arquivo `manifest.json` com instruções |
| [Squoosh](https://squoosh.app/) | Compactador e conversor de imagens via WebAssembly em execução local. <br>`#imagens` `#compressao` `#webassembly` | `Open Source (Apache-2.0)` | Otimização sem envio de dados a servidores remotos | Suporta codecs modernos como AVIF e WebP |
| [SVGOMG](https://svgomg.net/) | Interface gráfica intuitiva para o otimizador SVGO. <br>`#svg` `#otimizacao` `#performance` | `Open Source` | Redução no peso de vetores SVG para a web | Permite habilitar e desligar flags de limpeza |
| [TinyPNG](https://tinypng.com/) | Serviço de compressão inteligente com perda imperceptível para WebP, PNG e JPEG. <br>`#imagens` `#otimizacao` `#api` | `Freemium` | Redução do peso de imagens para produção | API com cota gratuita mensal |

[Voltar ao Sumário](#sumario)

---

<a id="sec-14"></a>

### Performance e Monitoramento

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Bundlephobia](https://bundlephobia.com/) | Analisador de impacto de pacotes npm no bundle final do front-end. <br>`#npm` `#bundle` `#performance` | `Open Source` | Inspeção de peso minificado/gzipado antes do `npm i` | Avalia histórico de crescimento da lib |
| [Catchpoint](https://catchpoint.com/) | Plataforma empresarial de monitoramento de performance e infraestrutura. <br>`#monitoramento` `#infra` `#enterprise` | `Comercial / Pago` | Monitoramento global de latência e CDN | Foco em grandes corporações |
| [packagephobia](https://packagephobia.com/) | Analisador do tamanho de instalação física de dependências em disco. <br>`#npm` `#node_modules` `#disco` | `Open Source` | Prevenção de inchaço do diretório `node_modules` | Desenvolvido pelo criador do Bundlephobia |
| [PageSpeed Insights](https://pagespeed.web.dev/) | Auditoria oficial do Google baseada em métricas do Lighthouse e dados CrUX. <br>`#performance` `#lighthouse` `#core-web-vitals` | `Gratuito` | Diagnóstico de métricas de campo e laboratório (LCP, CLS, INP) | Integrado ao Search Console |
| [Yellow Lab Tools](https://yellowlab.tools/) | Analisador estático focado na qualidade de arquitetura de CSS e DOM. <br>`#auditoria` `#frontend` `#qualidade` | `Open Source` | Detecção de problemas técnicos que o Lighthouse ignora | Pode ser executado localmente via CLI |

[Voltar ao Sumário](#sumario)

---

<a id="sec-15"></a>

### Email e Entregabilidade

| Recurso | Descrição & Tags | Licença / Modelo | Caso de Uso | Observações |
| :--- | :--- | :--- | :--- | :--- |
| [Mail Tester](https://mail-tester.com/) | Analisador de pontuação de spam e conformidade de entregabilidade de emails. <br>`#email` `#spam` `#deliverability` | `Freemium` | Diagnóstico de DNS, SPF, DKIM, DMARC e SpamAssassin | Testes avulsos diários gratuitos |

[Voltar ao Sumário](#sumario)

---

## Manutenção e Diretrizes de Contribuição

Para garantir a escalabilidade e a qualidade deste catálogo, siga estas diretrizes ao adicionar ou atualizar itens:

1. **Ordenação:** Mantenha as categorias organizadas pelo sumário. Dentro de cada categoria, adicione os recursos por ordem alfabética do nome.
2. **Formatação de Tags:** Use apenas minúsculas, separadas por hífen e sem acentuação (ex.: `#open-source`, `#design-system`).
3. **Validação de Modelo de Acesso:** Certifique-se de marcar com exatidão se o serviço é `Open Source`, `Gratuito`, `Freemium` ou `Comercial / Pago`.
4. **Propriedade e Licenças:** Sempre alerte se um ativo exigir atribuição autoral obrigatória ou envolver marcas registradas.