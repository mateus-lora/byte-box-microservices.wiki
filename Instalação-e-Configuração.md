Para configurar e executar o aplicativo Byte Box localmente, é essencial ter Node.js (v18 ou superior), npm ou yarn, Expo CLI e Docker Desktop instalados; além disso, para visualizar a aplicação, é necessário um emulador de dispositivo (Android Studio ou Xcode) ou o aplicativo Expo Go no seu smartphone.

## Configurando o Frontend (Aplicativo Mobile - React Native)

Primeiro, clone o repositório do frontend do Byte Box, instale suas dependências usando npm install (ou yarn install), e então inicie o projeto executando npx expo start (ou npm start/yarn start); após o Metro Bundler iniciar, você poderá escanear o QR Code exibido com o aplicativo Expo Go no seu smartphone ou pressionar 'a' para Android ou 'i' para iOS no terminal para abrir o aplicativo no emulador configurado.

## Configurando o Backend (Microsserviços Java com Spring Boot e Docker)

Para o backend, clone o repositório correspondente e, no diretório raiz onde se encontra o docker-compose.yml, execute docker-compose up --build -d para construir e iniciar os microsserviços Java com Spring Boot e o banco de dados em seus contêineres Docker; você pode verificar o status dos serviços com docker-compose ps e, para que o aplicativo móvel se comunique corretamente, certifique-se de que a URL da API no frontend aponte para http://localhost:8765, que é o endereço do Gateway API exposto pelos contêineres do backend.

## Fluxo de Comunicação Local

Com o frontend e o backend rodando localmente, o aplicativo Byte Box no seu telemóvel enviará requisições para o Gateway API (configurado para localhost), que por sua vez roteará essas requisições para o microsserviço Spring Boot correto (ambos em contêineres Docker), o qual processará a solicitação, interagitá com o banco de dados (também em um contêiner Docker, se necessário) e enviará a resposta de volta através do Gateway API para ser exibida no aplicativo.

## Parando os Serviços Docker

Caso precise parar os serviços Docker do backend, basta navegar até o diretório raiz do seu repositório do backend e executar o comando docker-compose down, que irá interromper e remover os contêineres, redes e volumes criados.