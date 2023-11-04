# 2. Padrões de Projeto

Abaixo estão os padroes de projetos utilizados no desenvolvimento do sistema.

##  ● Padrão Adapter

 O padrão adapter foi utilizado no contexto de adptar diferentes formas de processar e fazer o pagamento, o sistema de estacionamento desenvolvido, permite que o usuario efetue o pagamento do seu ticket, portanto, o valor é calculado e é direcionado para um sistema de pagamento aleatório, e no caso, o estacionamento possuem sistemas de pagamentos diferentes, SystemA e SystemB, onde cada um processa e emite o pagamento de sua maneira. Portanto, foi usado uma interface para adaptar esses sistemas de pagamento, permitindo que cada um processe o pagamento de sua maneira.

![Captura de tela de 2023-11-03 19-49-58](https://github.com/dalmo123/TrabalhoFinal-POO2/assets/66819868/6d4a9ec3-23ef-4a8a-a103-bdccd26c251b)

```
public interface PaymentAdapter {
    void makePayment(double amount);
}
```

```
public class PaymentSystemAAdapter implements PaymentAdapter{

    private final PaymentSystemA systemA;

    public PaymentSystemAAdapter(PaymentSystemA systemA) {
        this.systemA = systemA;
    }
    @Override
    public void makePayment(double amount) {
        systemA.processPayment(amount);
    }
}

```

 * No exemplo da foto,a classe PaymentSystemAAdapter, implementa a interface PaymentAdapter e direciona para uma nova classe chamadaSystemA par a processar o pagamento da maneira dela, a mesma coisa se aplica para o SystemB.

***
##  ● Padrão Factory

 O padrão Factory foi criado para centralizar o processo de instanciação e criação de objetos do tipo Vehicle. A fabrica diferencia os tipos de Vehicle pelo atributo type(motorcycle, car, truck) , além do mais, com a fabrica, o objeto que requer o Vehicle e solicita a criação atraves do factory nao precisa saber como o Vehicle está sendo criado, diminuindo o acoplamento.

```
public interface VehicleFactory {
    Vehicle createVehicle(String type);
}
```

```
@Component
public class VehicleFactoryImpl implements VehicleFactory{

    @Autowired
    private VehicleRepository vehicleRepository;
    @Override
    public Vehicle createVehicle(String type) {
        return switch (type) {
            case "car" -> vehicleRepository.save(new Car());
            case "motorcycle" ->
                    vehicleRepository.save(new Motorcycle());
            case "truck" -> vehicleRepository.save(new Truck());
            default -> throw new IllegalArgumentException("Tipo de veículo não suportado.");
        };
    }
}

```

 * Nesse exemplo, podemos ver a clase VehicleFactoryImpl verificando o tipo de vehicle que ele recebeu e instanciando um novo objeto Vehicle 
   do tipo correto, como foi dito anteriormente, é interessante centralizarmos a criação em um local e também omitir como os veiculos novos 
   sao instanciados mantendo as responsabilidades separadas.

***

##  ● Padrão Observer

 O padrão observer é bastante utilizado e mais comum visto para definir uma relação de um-para-muitos, no entanto, no contexto do codigo, ele foi adaptado para uma relação de um-para-um, haja vista que ele foi aplicado em um contexto de monitorar a entrada e saida de veiculos no estacionamento, enviando uma msg para a central toda vez que um veiculo entra e sai do estacionamento.

```
public interface ParkingLotObserver {
    void onVehicleEnter();
    void onVehicleExit();
}
```

* No primeiro snippet, temos a interface do observador.

```
@Component
public class ParkingLotObserverComponent {

    private List<ParkingLotObserver> observers = new ArrayList<>();

    public void addObserver(ParkingLotObserver observer) {
        observers.add(observer);
    }

    public void removeObserver(ParkingLotObserver observer) {
        observers.remove(observer);
    }

    public void notifyObserversOnVehicleEnter() {
        for (ParkingLotObserver observer : observers) {
            observer.onVehicleEnter();
        }
    }

    public void notifyObserversOnVehicleExit() {
        for (ParkingLotObserver observer : observers) {
            observer.onVehicleExit();
        }
    }
}
```

* No segundo, temos a classe que possui as operações do meu observador.

```
public ParkingLot createParkingLot(int totalSpaces) {
        ParkingLot parkingLot = new ParkingLot();
        parkingLot.setTotalSpaces(totalSpaces);
        parkingLot.setAvailableSpaces(totalSpaces);
        parkingLot.setState(ParkingLotState.FREE);

        ConsoleParkingLotObserver consoleParkingLotObserver = new ConsoleParkingLotObserver();
        parkingLotObserverComponent.addObserver(consoleParkingLotObserver);

        return parkingLotRepository.save(parkingLot);
    }

//trecho observador
        ConsoleParkingLotObserver consoleParkingLotObserver = new ConsoleParkingLotObserver();
        parkingLotObserverComponent.addObserver(consoleParkingLotObserver);
```

```
  public void decrementAvailableSpaces(ParkingLot parkingLot) {
        if (parkingLot.getAvailableSpaces() > 0) {
            parkingLot.setAvailableSpaces(parkingLot.getAvailableSpaces() - 1);
            parkingLotObserverComponent.notifyObserversOnVehicleEnter();
        }
    }

    public void incrementAvailableSpaces(ParkingLot parkingLot) {
        if (parkingLot.getAvailableSpaces() < parkingLot.getTotalSpaces()) {
            parkingLot.setAvailableSpaces(parkingLot.getAvailableSpaces() + 1);
            parkingLotObserverComponent.notifyObserversOnVehicleExit();
        }
    }
```


* Nos ultimos dois snippets, temos a classe ParkingLotService, onde o observador é instanciado na criação do estacionamento, para que ele consiga observar o estacionamento apos a criação, e dentro da ParkingLotService, quando um veiculo entra é decrementado o numero de vagas disponiveis do estacionamento, chamando o observador para emitir a mensagem que um veiculo saiu do estacionamento, a mesma ideia se aplica ao veiculo sair, no entanto, incrementando.


***

##  ● Padrão State

 O padrão de projeto State, por mais que nao tenha sido introduzido na disciplina de maneira direta, foi um padrão que estudando possiveis padrões no contexto do estacionamento eu achei interessante e quis adiciona-lo. O padrão de projeto State é um padrão comportamental que permite que um objeto mude seu comportamento quando o seu estado interno é alterado. No estacionamento DSI, existe uma tela de LED em frente ao estacionamento, que possuem alguns estados FREE e FULL, quando o estado interno do estacionamento tiver FULL significa que nao há mais vagas no estacionamento, mandando uma mensagem direta para o painel de LED e atualizando ele e impossibilitando a entrada de novos Vehicles, e pensando de maneira contrária, o FREE simboliza e emite uma mensagem dizendo que há vagas disponiveis no estacionamento.

```
public enum ParkingLotState {
    FULL,
    FREE
}
```

 * Nessa primeira imagem, é uma classe ENUM que foi uma maneira que eu pensei de colocar o ESTADO do estacionamento dentro do DOMAIN, onde 
   dentro desse enum possuem 2 estados FULL E FREE.

```
public interface State {
    void handleParking(ParkingLot parkingLot);
}
```

 * No segundo snippet a interface State.

```
@Component
public class AvailableState implements State{

    @Autowired
    private ParkingLotRepository parkingLotRepository;
    @Override
    public void handleParking(ParkingLot parkingLot) {
        parkingLot.setState(ParkingLotState.FREE);
        parkingLotRepository.save(parkingLot);
        new LedDisplay().showEmptyMessage();
    }
}
```

 * Na terceira, a classe AvailableState, que no caso, seta o State para FREE que como foi dito anteriormente, tem vagas disponiveis no 
   estacionamento, portanto quando ele SETA para FREE ele ja aciona o LedDisplay().showEmptyMessage(); para direcionar o STATE para o led na 
   frente do estacionamento

```
@Component
public class FullState implements State{

    @Autowired
    private ParkingLotRepository parkingLotRepository;

    @Override
    public void handleParking(ParkingLot parkingLot) {
        parkingLot.setState(ParkingLotState.FULL);
        parkingLotRepository.save(parkingLot);
        new LedDisplay().showFullMessage();
    }
}
```

 * O quarto snippet é a mesma ideia da 3a, no entanto seta o state para FULL (nao há mais vagas disponiveis).
```
public class LedDisplay {

    public void showFullMessage() {
        System.out.println("Estacionamento Cheio: Não há mais vagas disponíveis.");
    }

    public void showEmptyMessage() {
        System.out.println("Estacionamento Livre: Vagas disponíveis para estacionar.");
    }
}
```

 * Nesse snippet, apenas mostra o que seria a ideia de direcionar um conteudo para o painel de LED.
```
 if (isParkingLotFull(parkingLot)) {
                return false;
            }
```

 * Trecho do codigo dentro do metodo AddVehicle que verifica o state antes de adicionar o veiculo.

```
private boolean isParkingLotFull(ParkingLot parkingLot) {
        int availableSpace = parkingLot.getAvailableSpaces();
        boolean isFull = availableSpace == 0;
        if (isFull && parkingLot.getState() != ParkingLotState.FULL)
            fullState.handleParking(parkingLot);
        return isFull;
    }

```
 * Funçao chamada dentro de addVehicle para validar o State caso necessite. A mesma ideia é aplicada para setar FREE, quando um veiculo
   é removido o estado tb é checado.



***
##  ● Padrão Strategy

 O padrão de projeto Strategy nos permite construir diferentes algoritmos que podem ser utilizados de forma intercambiável, oferecendo flexibilidade e facilitando a manuntenção do código em si. No contexto do estacionamento, o Strategy foi utilizado para definir diferentes estratégias para fazer a cobrança do ticket do estacionamento. Por exemplo, veiculos que chegavam ao estacionamento de dia, entram na forma de pagamento matutino(R$5,00), a tarde (R$7,00) e a noite (R$ 10,00), portanto, pensando na ideia em que um estacionamento de fato possui um horário que é mais requirido, é uma estrategia interessante de se ter no comércio e é bastante simples de se aplicar.

```
public interface PaymentCalculationStrategy {
    double calculateAmount(long hoursParked);

    boolean isApplicable(LocalDateTime checkInTime);
}
```

* Definição da interface do Strategy, no caso as classes AfternoonPayment, EveningPayment e MorningPayment, irão implementar essa interface, 
no entanto cada qual seguindo sua estrategia.

```
@Component
public class EveningPayment implements PaymentCalculationStrategy{

    @Override
    public double calculateAmount(long hoursParked) {
        double basePrice = 10.0;
        double pricePerHour = 10.0;
        return basePrice + (hoursParked - 1) * pricePerHour;
    }
    @Override
    public boolean isApplicable(LocalDateTime checkInTime) {
        int hourOfDay = checkInTime.getHour();
        return hourOfDay >= 17 && hourOfDay < 23;
    }
}
```

* Segue um exemplo da classe EveningPayment, que possui sua própria estratégia para calcular o valor do ticket. As classes MorningPayment, e 
  EveningPayment cada um aplica sua ideia seguindo a determinação da interface.

```
for (PaymentCalculationStrategy strategy : paymentStrategies) {
    if (strategy.isApplicable(checkInTime)) {
        double amount = strategy.calculateAmount(hoursParked);
        ticket.setPaid(true);
        processPayment(amount);
        parkingTicketRepository.save(ticket);
        return amount;
    }
}

```
* E para finalizar, a ultima imagem mostra como é definida a estrategia de pagamento, quando o metodo calculePayment(Long tickedID) é 
  chamado, ele passa por essa verificação para ver quais estrategias se encaixa nesse horário de checkIn, a que se encaixar, implementa sua 
  estrategia de cobrança e retorna o valor.






