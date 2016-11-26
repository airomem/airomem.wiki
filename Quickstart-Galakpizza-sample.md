# Code
You may take a look at project:
https://github.com/airomem/galakpizza/tree/quickie/galakpizza_n
This code was presented during Devoxx 2016. (video:https://www.youtube.com/watch?v=n_NXUk6POgY)
This is galactic pizza delivery - where every alien can order a pizza.

# Step 1 Prepare domain
Create some kind of root object (Root Agregate) that contains a state of your system.

https://github.com/airomem/galakpizza/blob/quickie/galakpizza_n/src/main/java/galakpizza/GalakPizzaCore.java

In this case it would start like this:
`
   elo kodu
`
`    public class GalakPizzaCore implements GalakPizzaService, Serializable {
      private static final long serialVersionUID = 1L;
      private final HashMap<String, PlanetOrders> orders = new HashMap<>();
      private AtomicLong ordersTotal = new AtomicLong(0);
`

The most important field is **orders** HashMap which contains orders for each planet.

# Step 2 - implement Business
Implement business methods.
In sample there were defined in interface:
`

    public interface GalakPizzaService  {
     void placeOrder(String planet, Variant variant, Size size);

     List<Order> takeOrdersFromBestPlanet();

     long countStandingOrders();
    
}
`

For instance **placeOrder **is implemented in GalakPizzaCore like this:
`
    public void placeOrder(String planet, Variant variant, Size size) {
        final Order order = new Order(planet, variant, size);
        assignOrderToPlanet(order);
        ordersTotal.incrementAndGet();
    }

`

# Step 3  make it persistent
There are  various possibilities - but one is simple wrap GalakPizzaCore.
Let's implement it one again - in new class:
`
    public class GalakPizza implements GalakPizzaService {
    final Persistent<GalakPizzaCore> controller;

    final Path storeFolder = Paths.get("pizzaStore");

    public GalakPizza() {
        controller = Persistent.loadOptional(storeFolder, () -> new GalakPizzaCore());
    }
`

As  you see we have selected a folder which will contain stored events.

Right now we should think which method of the domain is "event" that changes the state (and should be persisted).
We have two:
`
    public List<Order> takeOrdersFromBestPlanet() {
        return controller.executeAndQuery(core -> core.takeOrdersFromBestPlanet());
    }

    public void placeOrder(final String planet, final Variant variant, final Size size) {
        controller.execute(core -> core.placeOrder(planet, variant, size));
    }
`
And which is a simple query:
`
    public long countStandingOrders() {
        return controller.query(c -> c.countStandingOrders());
    }

  
`


And it is all.
# Summary
Whenever you restart the system all methods that go through controller.execute or controller.executeAndQuery are persisted restored.



# Things to remember

* make Root object serializable - als do not forget putting  private static final long serialVersionUID = 1L; //it helps
* execute (() -> ... ) it looks great with lambdas - but just before going to production replace it with full classes  (lambda serialization in java is a toy not a solution)
* execute methods are called sequentially (one at a time) - so you do not need synchronization there (hashmap is not synchronized)
* query methods are called concurrently  (and with execute) - so you have to take care about it (that is why there is atomiclong)
 (method getPlanetsSummary() (in code) is in fact **improper** because it works on map that should only be used inside execute()  - it is so because it is only debug method)



# What to read
Prevayler
Serialization in java
Concurrency



