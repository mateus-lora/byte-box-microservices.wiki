Este glossário tem como objetivo fornecer definições claras e concisas de termos e acrónimos-chave utilizados no desenvolvimento do projeto Byte Box, que envolve as tecnologias React Native (para o frontend móvel), Spring Boot (para o backend API) e Docker (para conteinerização). Ele serve como um recurso para garantir o alinhamento e a compreensão de toda a equipa sobre a terminologia do nosso aplicativo de e-commerce de livros físicos por assinatura.

## Desenvolvimento Frontend (React Native)
### React Native

**Definição:** Um framework de código aberto desenvolvido pelo Facebook para construir aplicativos móveis nativos (iOS e Android) usando JavaScript e React.

**Contexto no Projeto Byte Box:** A interface do utilizador do aplicativo móvel Byte Box, por onde os leitores assinam, gerenciam suas boxes e descobrem novas obras, é desenvolvida com React Native, permitindo uma única base de código para Android e iOS.

### Componente

**Definição:** Blocos de construção reutilizáveis da interface do utilizador em React Native, que encapsulam a lógica e o design.

**Contexto no Projeto Byte Box:** Criamos componentes como CardLivro para exibir os títulos dentro das boxes, BotaoAssinatura para o fluxo de compra e HeaderApp para a navegação do Byte Box, mantendo a consistência visual e facilitando o desenvolvimento.

### Expo

**Definição:** Um conjunto de ferramentas e serviços para desenvolver, construir, implantar e iterar rapidamente em aplicativos React Native.

**Contexto no Projeto Byte Box:** Utilizamos Expo para simplificar o processo de desenvolvimento e teste do aplicativo móvel Byte Box, especialmente durante a fase de prototipagem e testes das funcionalidades de curadoria e assinatura.

### React Context

**Definição:** Uma biblioteca para gestão de estado global de aplicações JavaScript. Ajuda a prever o estado da aplicação através de um único "store".

**Contexto no Projeto Byte Box:** Implementamos React Context para gerenciar o estado da autenticação do utilizador, os itens favoritos e os itens do carrinho de compras do Byte Box em todo o aplicativo.

### Hooks

**Definição:** Funções especiais em React que permitem usar o estado e outras funcionalidades do React em componentes de função.

**Contexto no Projeto Byte Box:** Usamos useState para gerenciar o estado local dos componentes (ex: formulários de login) e useEffect para carregar dados da API (ex: detalhes da box).

### Navegação

**Definição:** A forma como os usuários se movem entre as diferentes telas do aplicativo.

**Contexto no Projeto Byte Box:** Implementamos navegação baseada em pilha (stack navigation) e abas (tab navigation) para o fluxo de usuário no aplicativo.

## Desenvolvimento Backend (Spring Boot)
### Spring Boot

**Definição:** Um framework para o desenvolvimento rápido de aplicações baseadas em Spring, que simplifica a configuração e o deploy de serviços.

**Contexto no Projeto Byte Box:** O nosso backend da API REST do Byte Box é construído com Spring Boot, fornecendo endpoints para o aplicativo móvel gerenciar utilizadores, processar assinaturas, curar boxes de livros e rastrear pedidos.

### API REST (Representational State Transfer)

**Definição:** Um estilo arquitetural para sistemas distribuídos que utiliza operações HTTP padrão (GET, POST, PUT, DELETE) para interagir com recursos.

**Contexto no Projeto Byte Box:** A comunicação entre o aplicativo React Native do Byte Box e o backend do Spring Boot é feita através de chamadas a esta API REST para funcionalidades como login, busca de boxes de livros, gestão de perfil e processamento de pagamentos.

### Endpoint

**Definição:** Um ponto final de uma API, que é um URL específico para um recurso ou função.

**Contexto no Projeto Byte Box:** No Byte Box, o endpoint /api/boxes é usado para buscar as boxes de livros mensais disponíveis, /api/assinaturas para gerenciar as inscrições e /api/utilizadores para gerenciar os dados dos leitores.

### JPA (Java Persistence API)

**Definição:** Uma especificação Java para persistência de dados de objetos Java em bases de dados relacionais.

**Contexto no Projeto Byte Box:** Utilizamos JPA com Hibernate para mapear os nossos modelos de dados (ex: Livro, Usuario, Assinatura, BoxMensal) para a base de dados do Byte Box.

### Base de Dados Relacional (ex: PostgreSQL, MySQL)

**Definição:** Um tipo de base de dados que armazena e fornece acesso a pontos de dados que são relacionados entre si.

**Contexto no Projeto Byte Box:** O Spring Boot interage com a nossa base de dados PostgreSQL para armazenar todas as informações críticas do Byte Box, como detalhes dos livros, preferências dos leitores, histórico de assinaturas e dados de transações.

### Microsserviços

**Definição:** Uma abordagem arquitetural onde uma aplicação é construída como uma coleção de pequenos serviços independentes, comunicando-se através de APIs.

**Contexto no Projeto Byte Box:** Estamos a considerar a adoção de microsserviços para separar domínios como "Gestão de Assinaturas" e "Catálogo de Livros" no futuro.

### Autenticação JWT (JSON Web Token)

**Definição:** Um método seguro para transmitir informações entre partes como um objeto JSON compacto e autoconfiante.

**Contexto no Projeto Byte Box:** Usamos JWT para proteger as rotas da API e autenticar os usuários no aplicativo.

## DevOps e Infraestrutura (Docker)
### Docker

**Definição:** Uma plataforma para desenvolver, enviar e executar aplicações em contêineres isolados, que empacotam uma aplicação e todas as suas dependências.

**Contexto no Projeto Byte Box:** Usamos Docker para conteinerizar tanto o backend do Spring Boot quanto a base de dados do Byte Box, garantindo ambientes de desenvolvimento, teste e produção consistentes e isolados.

### Contêiner (Container)

**Definição:** Uma unidade executável leve e autónoma de software que inclui tudo o que é necessário para executar uma aplicação: código, runtime, ferramentas de sistema, bibliotecas e configurações.

**Contexto no Projeto Byte Box:** No Byte Box, o aplicativo React Native se conecta a um contêiner Docker do backend Spring Boot, que por sua vez se conecta a um contêiner Docker da base de dados PostgreSQL, simulando o ambiente de produção.

### Dockerfile

**Definição:** Um arquivo de texto que contém todas as instruções para construir uma imagem Docker.

**Contexto no Projeto Byte Box:** Temos um Dockerfile para o aplicativo Spring Boot do Byte Box, que define como a imagem da nossa API de e-commerce deve ser construída.

### Docker Compose

**Definição:** Uma ferramenta para definir e executar aplicações Docker multi-contêiner. Usa um arquivo YAML para configurar os serviços de uma aplicação.

**Contexto no Projeto Byte Box:** Utilizamos o docker-compose.yml para orquestrar o deploy local do backend (Spring Boot) e da base de dados (PostgreSQL) do Byte Box com um único comando, facilitando a configuração para novos desenvolvedores.

### Imagem Docker (Docker Image)

**Definição:** Um modelo somente leitura que é usado para criar contêineres. Contém o código da aplicação, bibliotecas, dependências e configurações.

**Contexto no Projeto Byte Box:** As imagens Docker da API e da base de dados do Byte Box são armazenadas num registo (ex: Docker Hub, GCR) e usadas para criar os contêineres em diferentes ambientes de deploy.

### Orquestração de Contêineres (ex: Kubernetes)

**Definição:** A automação da implantação, escalonamento, gestão e rede de contêineres.

**Contexto no Projeto Byte Box:** Para ambientes de produção de larga escala, prevemos a utilização de Kubernetes para gerenciar nossos contêineres do Byte Box.

## Termos Gerais do Projeto
### Agile/Scrum

**Definição:** Metodologias de desenvolvimento de software iterativas e incrementais focadas em entregas contínuas e flexibilidade às mudanças.

**Contexto no Projeto Byte Box:** Adotamos os princípios Agile e a metodologia Scrum para organizar o desenvolvimento do Byte Box, com sprints semanais e reuniões diárias.

### Backlog

**Definição:** Uma lista priorizada de funcionalidades, melhorias e correções de bugs que precisam ser desenvolvidas.

**Contexto no Projeto Byte Box:** O Product Backlog do Byte Box contém todas as ideias para novas curadorias, recursos do aplicativo e otimizações.