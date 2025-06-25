O aplicativo Byte Box foi feito para ser moderno e aguentar muitos usuários. Ele é dividido em partes, o que o torna mais fácil de desenvolver e manter.

![ArquiteturaMicroService drawio](https://github.com/user-attachments/assets/a614c7bb-ea2f-415b-afcd-f64765e0698d)

### Frontend

O Aplicativo no seu Celular (Frontend) é o que você usa no seu telemóvel, feito com React Native. Ele é a interface que o leitor interage diretamente, responsável por mostrar as boxes de livros, permitir assinar, comprar e ver seu perfil. O aplicativo não fala com cada serviço separadamente, mas sim com a Gateway API, que é a porta de entrada para o sistema.

### Backend

Os "Serviços" por Trás (Backend) são as partes que fazem o trabalho pesado, como guardar os livros e gerenciar as assinaturas, feitas em Java com Spring Boot. Em vez de um programa gigante, o sistema é dividido em várias partes pequenas, os microsserviços, cada uma com uma tarefa específica. Por exemplo, há um serviço apenas para gerenciar as assinaturas, outro para cuidar do catálogo de livros e da curadoria das boxes, um para gerenciar as contas de utilizador, e um último para processar os pagamentos. Essa divisão facilita muito, pois se um serviço como o de pagamentos fica lento, o resto do aplicativo continua funcionando normalmente, e é mais fácil para as equipas trabalharem em diferentes partes ao mesmo tempo.

### Contêineres Docker

As "Caixinhas" (Contêineres Docker) são onde cada um desses microsserviços (e até o banco de dados) roda. Cada microsserviço está dentro de uma "caixinha" virtual, que é um contêiner Docker. Isso garante que o ambiente de execução seja sempre o mesmo, seja no computador do programador ou no servidor final. Para isso, criamos "receitas" (Dockerfile) para montar essas caixinhas e usamos o Docker Compose para ligar várias caixinhas juntas no nosso ambiente de desenvolvimento. Os benefícios são que tudo funciona igual em qualquer lugar, é mais fácil de instalar e de mover o sistema. Para muitos utilizadores, ferramentas como Kubernetes são usadas para gerenciar essas caixinhas automaticamente.

### Gateway API

A "Porta de Entrada" (Gateway API) funciona como a receção de um prédio. O aplicativo do telemóvel fala apenas com ela, sendo a única parte do sistema que fica visível por fora. Ela serve para simplificar a comunicação para o aplicativo, que não precisa saber onde cada serviço está. Além disso, ajuda na segurança, verificando quem pode entrar antes de encaminhar para os serviços, e encaminha as solicitações para o microsserviço certo (por exemplo, um pedido de assinatura vai para o Serviço de Assinaturas).

### Como o Byte Box Conversa?

Como o Byte Box "Conversa" segue um fluxo claro: Primeiro, você usa o aplicativo Byte Box no seu telemóvel. Em seguida, o aplicativo envia um pedido para a Gateway API. A Gateway API verifica o pedido e o manda para o microsserviço correto, que está rodando na sua "caixinha" Docker. O microsserviço, então, faz o que precisa, podendo pegar dados do banco de dados (também em uma "caixinha" Docker, se necessário). O microsserviço manda a resposta para a Gateway API, que, por sua vez, envia a resposta de volta para o aplicativo no seu telemóvel, e você vê o resultado. Essa forma de construir o Byte Box o torna um aplicativo forte, fácil de dar manutenção e pronto para crescer à medida que mais pessoas assinam e novas formas de curadoria de livros são adicionadas.