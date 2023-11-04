# 2. Padrões de Projeto

Abaixo estão os padroes de projetos utilizados para o desenvolvimento do sistema.

##  ● Padrão Adapter

 O padrão adapter foi utilizado no contexto de adptar diferentes formas de processar e fazer o pagamento, o sistema de estacionamento desenvolvido, permite que o usuario efetue o pagamento do seu ticket, portanto, o valor é calculado e é direcionado para um sistema de pagamento aleatório, e no caso, o estacionamento possuem sistemas de pagamentos diferentes, SystemA e SystemB, onde cada um processa e emite o pagamento de sua maneira. Portanto, foi usado uma interface para adaptar esses sistemas de pagamento, permitindo que cada um processe o pagamento de sua maneira.

![Captura de tela de 2023-11-03 19-49-58](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/6d4a9ec3-23ef-4a8a-a103-bdccd26c251b)

![Captura de tela de 2023-11-03 19-49-24](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/da03524c-8e63-4773-90b2-d914c328119b)


 * No exemplo da foto,a classe PaymentSystemAAdapter, implementa a interface PaymentAdapter e direciona para uma nova classe chamadaSystemA par a processar o pagamento da maneira dela, a mesma coisa se aplica para o SystemB.


***
##  ● Padrão Factory

 O padrão Factory foi criado para centralizar o processo de instanciação e criação de objetos do tipo Vehicle. A fabrica diferencia os tipos de Vehicle pelo atributo type(motorcycle, car, truck) , além do mais, com a fabrica, o objeto que requer o Vehicle e solicita a criação atraves do factory nao precisa saber como o Vehicle está sendo criado, diminuindo o acoplamento.

![Captura de tela de 2023-11-03 20-38-24](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/3386d166-7132-4d56-927f-3fd4f51b97ab)

 * Nesse exemplo, podemos ver a clase VehicleFactoryImpl verificando o tipo de vehicle que ele recebeu e instanciando um novo objeto Vehicle 
   do tipo correto, como foi dito anteriormente, é interessante centralizarmos a criação em um local e também omitir como os veiculos novos 
   sao instanciados mantendo as responsabilidades separadas.

***

##  ● Padrão Observer

 O padrão observer é bastante utilizado e mais comum visto para definir uma relação de um-para-muitos, no entanto, no contexto do codigo, ele foi adaptado para uma relação de um-para-um, haja vista que ele foi aplicado em um contexto de monitorar a entrada e saida de veiculos no estacionamento, enviando uma msg para a central toda vez que um veiculo entra e sai do estacionamento.


![Captura de tela de 2023-11-03 20-51-38](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/84d35837-0c68-47c5-a370-f5094bf26e8a)

* Na primeira imagem, temos a interface do observador.

![Captura de tela de 2023-11-03 20-52-17](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/e77b5af2-3efa-4006-a0ce-33ba4a9bd149)

* Na segunda, temos a classe que possui as operações do meu observador.

![Captura de tela de 2023-11-03 20-54-05](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/923c43a9-7921-4416-8103-76d151d7e12c)

![Captura de tela de 2023-11-03 20-56-45](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/3ff04da1-b6cc-40d9-b454-8e020c3f4123)

* Na terceira e na quarta imagem, temos a classe ParkingLotService, onde o observador é instanciado na criação do estacionamento, para que ele consiga observar o estacionamento apos a criação, e dentro da ParkingLotService, quando um veiculo entra é decrementado o numero de vagas disponiveis do estacionamento, chamando o observador para emitir a mensagem que um veiculo saiu do estacionamento, a mesma ideia se aplica ao veiculo sair, no entanto, incrementando.


***

##  ● Padrão State

 O padrão de projeto State, por mais que nao tenha sido introduzido na disciplina de maneira direta, foi um padrão que estudando possiveis padrões no contexto do estacionamento eu achei interessante e quis adiciona-lo. O padrão de projeto State é um padrão comportamental que permite que um objeto mude seu comportamento quando o seu estado interno é alterado. No estacionamento DSI, existe uma tela de LED em frente ao estacionamento, que possuem alguns estados FREE e FULL, quando o estado interno do estacionamento tiver FULL significa que nao há mais vagas no estacionamento, mandando uma mensagem direta para o painel de LED e atualizando ele e impossibilitando a entrada de novos Vehicles, e pensando de maneira contrária, o FREE simboliza e emite uma mensagem dizendo que há vagas disponiveis no estacionamento.


![Captura de tela de 2023-11-03 21-04-34](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/ee2d7ac2-23e4-4863-940d-1a7d0ce54fd5)

 * Nessa primeira imagem, é uma classe ENUM que foi uma maneira que eu pensei de colocar o ESTADO do estacionamento dentro do DOMAIN, onde dentro desse enum possuem 2 estados FULL E FREE.

![image](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/9dc869a5-42e6-46ed-b778-c229433a0b60)

 * Na segunda imagem a interface State.

![Captura de tela de 2023-11-03 21-04-49](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/78c6d0a7-c1c2-46a0-93c9-23628f3cc460)

 * Na terceira, a classe AvailableState, que no caso, seta o State para FREE que como foi dito anteriormente, tem vagas disponiveis no 
   estacionamento, portanto quando ele SETA para FREE ele ja aciona o LedDisplay().showEmptyMessage(); para direcionar o STATE para o led na 
   frente do estacionamento

![Captura de tela de 2023-11-03 21-04-57](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/79c7214b-211f-4f9c-b7f3-bad47b968a68)

 * A quarta imagem é a mesma ideia da 3a, no entanto seta o state para FULL (nao há mais vagas disponiveis).

![Captura de tela de 2023-11-03 21-05-20](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/5e824cac-a15d-470b-9a65-aeb91b6a5287)

 * Na penultima imagem, apenas mostra o que seria a ideia de direcionar um conteudo para o painel de LED.

![image](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/03140f56-1bf3-4d0f-87b4-65155ce8be5b)

 * Na imagem 5, é mostrado um trecho dentro do método AddVehicle em ParkingLotService que verifica o state antes de adicionar e criar o 
   veiculo no contexto do estacionamento. A mesma ideia para o RemoveVehicle.

***
##  ● Padrão Strategy

 O padrão de projeto Strategy nos permite construir diferentes algoritmos que podem ser utilizados de forma intercambiável, oferecendo flexibilidade e facilitando a manuntenção do código em si. No contexto do estacionamento, o Strategy foi utilizado para definir diferentes estratégias para fazer a cobrança do ticket do estacionamento. Por exemplo, veiculos que chegavam ao estacionamento de dia, entram na forma de pagamento matutino(R$5,00), a tarde (R$7,00) e a noite (R$ 10,00), portanto, pensando na ideia em que um estacionamento de fato possui um horário que é mais requirido, é uma estrategia interessante de se ter no comércio e é bastante simples de se aplicar.


![Captura de tela de 2023-11-03 22-24-10](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/703a4ef0-905f-43e2-99cb-be0d23169b80)

* Definição da interface do Strategy, no caso as classes AfternoonPayment, EveningPayment e MorningPayment, irão implementar essa interface, 
no entanto cada qual seguindo sua estrategia.

![Captura de tela de 2023-11-03 22-24-30](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/b7f82dd7-24b0-4e72-ae13-54eb75ad324b)

* Segue um exemplo da classe EveningPayment, que possui sua própria estratégia para calcular o valor do ticket.

![Captura de tela de 2023-11-03 22-25-37](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/280cc0a9-b575-4a35-89da-1b0cd17bcf88)

* E para finalizar, a ultima imagem mostra como é definida a estrategia de pagamento, quando o metodo calculePayment(Long tickedID) é 
  chamado, ele passa por essa verificação para ver quais estrategias se encaixa nesse horário de checkIn, a que se encaixar, implementa sua 
  estrategia de cobrança e retorna o valor.






