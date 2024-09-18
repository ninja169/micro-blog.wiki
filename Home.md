# Observer Pattern in PHP and Symfony

**Introduction**

The Observer Pattern is a behavioral design pattern that defines a one-to-many relationship between objects.

* When the state of one object (the subject) changes, all its dependent objects (observers) are notified and updated automatically.
* This pattern promotes loose coupling, as the subject doesn't need to know the details of its observers—just that they need to be notified.

In PHP, the Observer Pattern can be implemented using standard object-oriented principles. Symfony, being an event-driven framework, uses a similar mechanism through its EventDispatcher component, where an event is the subject, and listeners/subscribers act as observers.

### Use Cases of the Observer Pattern in Symfony
The Observer Pattern, as implemented through Symfony's EventDispatcher component, is widely used in scenarios where certain actions or changes in the application should trigger automatic reactions from multiple components. Here are some common use cases:

1. User Registration
When a user registers on a Symfony-based application, several actions might need to occur:

* Send a welcome email.
* Log the registration activity.
* Trigger an event to update statistics.
* Notify third-party services about the new user.

2. Order Processing
In an e-commerce system, placing an order could trigger several events:

* Update inventory.
* Send order confirmation emails.
* Log transaction details.
* Trigger shipment processes.

3. Logging and Auditing
When critical actions occur (like a change in user roles, payments, or configuration updates), you may want to log the event or send an alert:

* Audit log entries for role changes.
* Email notifications to administrators for certain critical actions.
* Listeners attached to these events can handle the logging or auditing transparently without modifying the core logic of the system.

**### Advantages of the Observer Pattern in Symfony**
1. Loose Coupling
The observer pattern promotes loose coupling between components. For instance, the object triggering the event (subject) doesn't need to know the details about which observers (listeners) are listening to it. This makes the system more modular and easier to maintain.

Example: The code that creates a user doesn't need to know about email sending, logging, or third-party notifications. These tasks are handled by listeners that observe the user registration event.

2. Extensibility
The event-based system in Symfony allows you to extend functionality without modifying existing code. New listeners can be added easily for new behaviors, and they will automatically respond to relevant events.

Example: If you need to send a notification to a CRM system whenever an order is placed, you simply create a new listener for the order event, without modifying the order-processing code.

3. Separation of Concerns
By using the observer pattern, responsibilities are distributed among various components rather than being concentrated in a single place. Each listener can focus on a single responsibility.

Example: One listener handles sending emails, while another handles logging. They do not interfere with each other’s logic.
4. Improved Testing
Listeners can be independently tested without needing to trigger the whole application flow. This modular design simplifies testing and improves code quality.

Example: You can write unit tests for an email-sending listener by triggering a mock event, without needing to perform a real user registration.

5. Decoupled Event Flow
The event-dispatching system allows the core business logic to be separated from auxiliary functionalities (e.g., sending notifications, updating external services), enabling cleaner code and easier debugging.

6. Dynamic Behavior
Symfony’s event system allows behavior to be dynamically altered at runtime, such as adding or removing listeners based on configuration or specific conditions.

Example: You could register specific listeners only when the application is in production mode, skipping them in development or testing environments.

7. Reusability
Listeners and event handling can be reused across multiple parts of the application or even different projects. Once a listener is created, it can be easily attached to various events.



**Example in PHP (Basic Implementation)**
In this example, we will create a simple weather station system, where multiple display units observe changes in the weather station’s data (temperature, pressure, etc.).

**Step 1: Define Interfaces for Subject and Observer**

`// Observer Interface`

`interface Observer {`

    `public function update(float $temperature, float $pressure, float $humidity): void;`

`}`

`// Subject Interface`

`interface Subject {`

    `public function attach(Observer $observer): void;`

    `public function detach(Observer $observer): void;`

    `public function notify(): void;`

`}`

**Step 2: Implement the Subject (WeatherStation)**

`class WeatherStation implements Subject {`

    `private $observers = [];`

    `private $temperature;`

    `private $pressure;`

    `private $humidity;`


    `public function attach(Observer $observer): void {`
        `$this->observers[] = $observer;`
    `}`

    `public function detach(Observer $observer): void {`
        `$this->observers = array_filter($this->observers, function($obs) use ($observer) {`
            `return $obs !== $observer;`
        `});`
    `}`

    `public function notify(): void {`
        `foreach ($this->observers as $observer) {`
            `$observer->update($this->temperature, $this->pressure, $this->humidity);`
        `}`
    `}`

    `// Simulating weather data change`
    `public function setWeatherData(float $temperature, float $pressure, float $humidity): void {`
        `$this->temperature = $temperature;`
        `$this->pressure = $pressure;`
        `$this->humidity = $humidity;`
        `$this->notify();`
    `}`
`}`

**Step 3: Implement Observers (Display Units)**

`class PhoneDisplay implements Observer {`

    `public function update(float $temperature, float $pressure, float $humidity): void {`

        `echo "Phone Display -> Temp: $temperature, Pressure: $pressure, Humidity: $humidity\n";`

    `}`
`}`

`class WindowDisplay implements Observer {`

    `public function update(float $temperature, float $pressure, float $humidity): void {`

        `echo "Window Display -> Temp: $temperature, Pressure: $pressure, Humidity: $humidity\n";`

    `}`
`}`

**Step 4: Using the Pattern**
`$weatherStation = new WeatherStation();

$phoneDisplay = new PhoneDisplay();

$windowDisplay = new WindowDisplay();

$weatherStation->attach($phoneDisplay);

$weatherStation->attach($windowDisplay);


// Simulating weather change

$weatherStation->setWeatherData(25.5, 1013, 65);


// Output:

// Phone Display -> Temp: 25.5, Pressure: 1013, Humidity: 65

// Window Display -> Temp: 25.5, Pressure: 1013, Humidity: 65
`



### **Now, with the Observer Pattern:**

* The WeatherStation class doesn't need to know anything about the specific functionalities (like displaying temperature or logging).
* Each Observer (TemperatureDisplay, Logger) is responsible for its own task, and we can easily attach observers without modifying the WeatherStation class.
* This results in cleaner, decoupled code that's easier to maintain and extend.

### **PHP's library (SPL)**
Please check link [https://www.php.net/manual/en/intro.spl.php](https://www.php.net/manual/en/intro.spl.php)



## Observer Pattern in Symfony (Using EventDispatcher)

In Symfony, the Observer Pattern is essentially implemented through the EventDispatcher component, which provides a way to trigger events (the subject) and notify listeners (the observers).

**Event Dispatcher:**
The traffic controller of Symfony’s event system, dispatching events and managing who listens to them.

**Events:**
These are specific moments within Symfony’s workflow, such as handling a request or response, that you can hook into and execute custom code.
For example the Symfony's Kernel Event: https://medium.com/@dams_crr/mastering-symfonys-kernel-events-listeners-vs-subscribers-54be05bbe8fa#:~:text=Event%20Listeners%3A%20PHP%20callables%20that,along%20with%20corresponding%20handling%20methods.

**Event Listeners:** 
PHP callables that listen for an event and act when it’s dispatched.

**Event Subscribers:** 
Classes that implement EventSubscriberInterface and define a list of events they're interested in, along with corresponding handling methods.


Here’s an example of how you can implement it:

**Step 1: Create an Event**

First, create a custom event that will be the "subject" in this pattern.

`namespace App\Event;`

`use Symfony\Contracts\EventDispatcher\Event;`

`class WeatherChangeEvent extends Event {`
    `public const NAME = 'weather.change';`
    
    `private $temperature;`
    `private $pressure;`
    `private $humidity;`

    `public function __construct(float $temperature, float $pressure, float $humidity) {`
        `$this->temperature = $temperature;`
        `$this->pressure = $pressure;`
        `$this->humidity = $humidity;`
    `}`

    `public function getTemperature(): float {`
        `return $this->temperature;`
    `}`

    `public function getPressure(): float {`
        `return $this->pressure;`
    `}`

    `public function getHumidity(): float {`
        `return $this->humidity;`
    `}`
`}`


**Step 2: Create Listeners (Observers)**

Create listeners that will "observe" the weather change event and react to it.

`namespace App\EventListener;`

`use App\Event\WeatherChangeEvent;`

`class PhoneDisplayListener {`

    `public function onWeatherChange(WeatherChangeEvent $event) {`

        `echo "Phone Display -> Temp: {$event->getTemperature()}, Pressure: {$event->getPressure()}, Humidity: {$event->getHumidity()}\n";`

    `}`
`}`

`class WindowDisplayListener {`

    `public function onWeatherChange(WeatherChangeEvent $event) {`

        `echo "Window Display -> Temp: {$event->getTemperature()}, Pressure: {$event->getPressure()}, Humidity: {$event->getHumidity()}\n";`

    `}`
`}`


**Step 3: Register Listeners as Services**

In Symfony, you register listeners as services, typically in the services.yaml file.

`services:

    App\EventListener\PhoneDisplayListener:
        tags:
            - { name: 'kernel.event_listener', event: 'weather.change', method: 'onWeatherChange' }

    App\EventListener\WindowDisplayListener:
        tags:
            - { name: 'kernel.event_listener', event: 'weather.change', method: 'onWeatherChange' }


Other ways of registering Listeners : [https://symfony.com/doc/current/components/event_dispatcher.html#the-dispatcher](https://symfony.com/doc/current/components/event_dispatcher.html#the-dispatcher)
`


**Step 4: Dispatch the Event**

Finally, dispatch the event from any part of your Symfony application (like a controller or service):

`namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;

use Symfony\Component\EventDispatcher\EventDispatcherInterface;

use App\Event\WeatherChangeEvent;

class WeatherController extends AbstractController {

    public function changeWeather(EventDispatcherInterface $dispatcher) {
        // Simulate new weather data
        $temperature = 26.5;
        $pressure = 1012;
        $humidity = 70;

        // Dispatch the event
        $event = new WeatherChangeEvent($temperature, $pressure, $humidity);
        $dispatcher->dispatch($event, WeatherChangeEvent::NAME);

        return $this->json(['status' => 'Weather data updated']);
    }
}
`