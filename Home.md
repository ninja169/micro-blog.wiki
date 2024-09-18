# Observer Pattern in PHP and Symfony

**Introduction**

The Observer Pattern is a behavioral design pattern that defines a one-to-many relationship between objects.
When the state of one object (the subject) changes, all its dependent objects (observers) are notified and updated automatically.
This pattern promotes loose coupling, as the subject doesn't need to know the details of its observers—just that they need to be notified.

In PHP, the Observer Pattern can be implemented using standard object-oriented principles. Symfony, being an event-driven framework, uses a similar mechanism through its EventDispatcher component, where an event is the subject, and listeners/subscribers act as observers.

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