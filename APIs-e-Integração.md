## Integração com Banco Central

As APIs do projeto Byte Box são construídas como um conjunto de microsserviços RESTful, utilizando o framework Spring Boot. Isso significa que o backend é modular, dividido em partes menores e independentes, cada uma responsável por uma funcionalidade específica (como gerenciamento de usuários, catálogo de livros e controle de assinaturas). Para o aplicativo móvel e outras integrações, todos esses serviços são acessíveis através de um ponto único: o Gateway API.

Um ponto crucial para o funcionamento do Byte Box, é a integração com o Banco Central. Através da API de câmbio fornecida pelo Banco Central, o sistema consegue obter as taxas de conversão de diferentes moedas em tempo real. Essa funcionalidade é vital para apresentar os valores dos produtos de acordo com a moeda desejada.

## Fluxo de Comunicação Local

O frontend, que é o aplicativo móvel em React Native, inicia a comunicação enviando requisições para o Gateway API. No ambiente local, essa comunicação é direcionada para o localhost, que é o seu próprio computador.

O Gateway API, que também está rodando em um contêiner Docker, atua como um intermediário. Ele recebe a requisição do frontend e a roteia para o microsserviço Spring Boot apropriado, que também está executando em seu próprio contêiner Docker. O microsserviço então processa a solicitação. Se necessário, ele interage com o banco de dados, que também está conteinerizado em Docker. Após o processamento, o microsserviço envia a resposta de volta para o Gateway API, que, por sua vez, encaminha essa resposta final para o aplicativo React Native, onde as informações são exibidas ao usuário.