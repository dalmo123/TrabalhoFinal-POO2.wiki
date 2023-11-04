# 4. Framework

##  ● Spring Framework

 * Eu utilizei no meu sistema de estacionamento DSI, o framework Spring, o Spring Framework é um dos frameworks de aplicativos mais populares 
   para o desenvolvimento de aplicativos Java. Ele oferece um ecossistema abrangente que visa simplificar o desenvolvimento de aplicativos, 
   promovendo boas práticas de programação e facilitando a criação de aplicativos robustos e escaláveis. 
 * Utilizei o [SpringInitializer ](https://start.spring.io/) para criar o meu projeto, adicionei as dependencias do Spring que eu utilizei que 
   no caso foram SpringWeb (API restfull), Spring Data JPA (persistencia dos dados), Lombok(codigo boilerplate, get, set, etc), Spring Boot 
   DevTools(ajudar no desenvolvimento, live reload, etc), H2 Database(banco de dados em memoria, mais simples). 

***

##  ● Por que o Spring Framework?

 * Optei pelo uso do Spring pois vejo que ele é bastante comum e bastante utilizado na industria, entao, achei que seria uma oportunidade 
   para aproveitar um trabalho da universidade para já me inteirar de tecnologias utilizadas na industria. 

***

##  ● Exemplos do spring na aplicação.
```
@Entity
@DiscriminatorValue("car")
public class Car extends Vehicle{

    @ManyToOne
    private ParkingLot parkingLot;

    @ManyToOne
    private ParkingTicket parkingTicket;
```

* A anotação @Entity é utilizada na modelagem de classes em Java que representam entidades de banco de dados. Quando uma classe é marcada 
  com @Entity, o Spring Data JPA mapeia essa classe para uma tabela correspondente no banco de dados.

* A anotação @ManyToOne é usada para estabelecer um relacionamento muitos-para-um entre entidades em um banco de dados.

```
@Controller
@RequestMapping("/parkinglots")
public class ParkingLotController {

    @Autowired
    private ParkingLotService parkingLotService;

    @PostMapping
    public ResponseEntity<ParkingLot> createParkingLot(@RequestParam int numberOfSpaces) {
        ParkingLot createdParkingLot = parkingLotService.createParkingLot(numberOfSpaces);
        return new ResponseEntity<>(createdParkingLot, HttpStatus.CREATED);
    }
```
 * @Controller é uma anotação usada para marcar classes como controladores no padrão arquitetural MVC (Model-View-Controller) do Spring.
 * @RequestMapping é uma anotação usada para mapear solicitações HTTP a métodos específicos dentro de um controlador.
 * @Autowired é usada no Spring Framework para realizar a injeção de dependência de forma automática.
 * @PostMapping é uma anotação utilizada no Spring MVC para mapear métodos de controlador a requisições HTTP do tipo POST.

Além dessas mencionadas, há diversas outras dentro do sistema, facilitando bastante a utilização de alguns recursos.


***

##  ● Vantagens e desvantages do uso do Spring.

 * Vantagens 

    1. Injeção de dependência facilitada.
    2. Simplificação do acesso a dados.
    3. Economiza o codigo boilerplate ( getters,setters,construtores, etc).
    4. Abstração da lógica WEB.
    5. Gerenciamento de requisições e respostas.
    6. Facilidade de integraçao com o banco de dados.
    7. Mapeamento entre objetos.
    8. Simplificade para usar um banco de dados(h2).
    9. Recarregamento automatico da aplicação.

 * Desvantagens
    1. Dependencia externa (problema com o próprio framework, pode acarretar em problemas no nosso sistema).
    2. Versões e atualizações ( mudanças no framework podem necessitar de adaptações e revisões no código).
   

 * Por fim, no meu ponto de vista, uma sistema utilizando um bom framework tende a ser bem mais eficiente e melhor do que nao utilizar. Na 
   minha opinião as novas tecnologias estao aí para serem utilizadas, portanto, no fim da listagem, acredito ser muito mais benéfico 
   utilizar o framework do que não utilizar.
***






