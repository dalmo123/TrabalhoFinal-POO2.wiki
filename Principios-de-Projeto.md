# 3. Principios de Projeto

Abaixo estão os principios de projetos utilizados no desenvolvimento do sistema.

##  ● Inversão de Dependêcias

```
private final List<PaymentCalculationStrategy> paymentStrategies;

    @Autowired
    public PaymentService(List<PaymentCalculationStrategy> paymentStrategies) {
        this.paymentStrategies = paymentStrategies;
    } 
```

 * Nesse trecho, a classe PaymentService recebe uma lista de PaymentCalculationStrategy por meio do construtor. Essas estratégias de cálculo 
   de pagamento são abstrações que definem um contrato a ser seguido pelas implementações concretas. A classe PaymentService depende dessa 
   abstração e não de uma implementação específica. Isso permite a injeção de diferentes estratégias de cálculo de pagamento, promovendo a 
   flexibilidade e extensibilidade do código.


***
##  ● Responsabilidade Única


```
    public Vehicle createVehicle(AddVehicleRequest vehicleRequest) {
        String type = vehicleRequest.getType();
        Vehicle createdVehicle = vehicleFactory.createVehicle(type);

        createdVehicle.setPlateNumber(vehicleRequest.getPlateNumber());
        createdVehicle.setModel(vehicleRequest.getModel());
        createdVehicle.setColor(vehicleRequest.getColor());
        createdVehicle.setNrRodas(vehicleRequest.getNrRodas());
        createdVehicle.setParkingLotId(vehicleRequest.getParkingLotId());
        createdVehicle.setParkingTicketId(vehicleRequest.getParkingTicketId());

        return vehicleRepository.save(createdVehicle);
    }

    public List<Vehicle> getAllVehicles() {
        return vehicleRepository.findAll();
    }

    public void removeVehicleById(Long id) {
        vehicleRepository.deleteById(id);
    }

```
* Nesse trecho do código, os metodos createVehicle, getAllVehicles e removeVehicleById estão bem definidos.
  1. createVehicle apenas seta os atributos de veiculo e salva no banco de dados.
  2. getAllVehicles apenas busca no banco de dados todos os veiculos e retorna.
  3. removeVehicleById recebe um id, faz a busca no banco de dados pelo Id e remove o vehicle.


```
 public boolean createParkingTicket(Long parkingLotId, Long vehicleId) {
        ParkingLot parkingLot = parkingLotRepository.findById(parkingLotId).orElse(null);
        Vehicle vehicle = vehicleRepository.findById(vehicleId).orElse(null);

        if (parkingLot != null && vehicle != null) {
            ParkingTicket newTicket = new ParkingTicket();
            newTicket.setVehicle(vehicle);
            newTicket.setParkingLot(parkingLot);
            newTicket.setCheckInTime(LocalDateTime.now());

            parkingTicketRepository.save(newTicket);
            return true;
        }

        return false;
    }


        public String closeParkingTicket(Long ticketId) {
            ParkingTicket ticket = parkingTicketRepository.findById(ticketId).orElse(null);
            if (ticket != null) {
                if (ticket.isPaid()) {
                    ticket.setCheckOutTime(LocalDateTime.now());
                    parkingTicketRepository.save(ticket);
                    return "Ticket closed successfully! Thank you for visiting.";
                } else {
                    return "The ticket has not been paid. Cannot close it.";
                }
            } else {
                return "Ticket not found.";
            }
        }

    public List<ParkingTicket> getAllOpenTickets(){
        return parkingTicketRepository.findByCheckOutTimeIsNull();
    }

    public List<ParkingTicket> getAllPaidTickets() {
        return parkingTicketRepository.findByCheckOutTimeIsNotNull();
    }

```
 * Os métodos dentro da classe ParkingTicketService possuem responsabilidades bem definidas:
   1. createParkingTicket cria um novo ticket para um veículo em um estacionamento.
   2. closeParkingTicket fecha um ticket existente.
   3. getAllOpenTickets e getAllPaidTickets retornam listas de tickets baseados em critérios específicos.


***
##  ● Aberto/Fechado


```
public interface PaymentCalculationStrategy {
    double calculateAmount(long hoursParked);
    boolean isApplicable(LocalDateTime checkInTime);
}
```

```
@Component
public class MorningPayment implements PaymentCalculationStrategy{
    @Override
    public double calculateAmount(long hoursParked) {
        double basePrice = 5.0;
        double pricePerHour = 5.0;
        return basePrice + (hoursParked - 1) * pricePerHour;
    }

    @Override
    public boolean isApplicable(LocalDateTime checkInTime) {
        int hourOfDay = checkInTime.getHour();
        return hourOfDay >= 9 && hourOfDay < 12;
    }
}
```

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

```
@Component
public class AfternoonPayment implements PaymentCalculationStrategy{

    @Override
    public double calculateAmount(long hoursParked) {
        double basePrice = 7.0;
        double pricePerHour = 7.0;
        return basePrice + (hoursParked - 1) * pricePerHour;
    }

    @Override
    public boolean isApplicable(LocalDateTime checkInTime) {
        int hourOfDay = checkInTime.getHour();
        return hourOfDay >= 13 && hourOfDay < 17;
    }
}


```

 * O código está aberto para extensão, permitindo a adição de novas estratégias de cálculo de pagamento sem alterar o código existente. 
   novas estratégias podem ser adicionadas implementando a interface PaymentCalculationStrategy.


***
##  ● Demeter

```
    @Autowired
    private ParkingLotService parkingLotService;
   
    @PostMapping
    public ResponseEntity<ParkingLot> createParkingLot(@RequestParam int numberOfSpaces) {
        ParkingLot createdParkingLot = parkingLotService.createParkingLot(numberOfSpaces);
        return new ResponseEntity<>(createdParkingLot, HttpStatus.CREATED);
    }
```

* Neste trecho, a classe ParkingLotController interage principalmente com ParkingLotService. Seguindo o Princípio de Demeter, a classe ParkingLotController está se comunicando diretamente apenas com seus amigos imediatos, como ParkingLotService. A classe não está acessando diretamente os métodos dos objetos dentro de ParkingLotService ou de outras classes diretamente, limitando sua interação aos objetos próximos.
  

