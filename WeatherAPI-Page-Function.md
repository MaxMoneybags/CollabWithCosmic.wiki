<h1>CollabWithCosmic Weather App</h1>

<h2>What is this app?</h2>

<p>This is a simple web application that shows weather information for different cities. It uses Spring Boot (a Java framework) and connects to WeatherAPI.com to get real weather data.</p>

<img src="https://via.placeholder.com/600x400?text=Weather+App+Screenshot" alt="Weather App Screenshot">

<h2>How it works</h2>

<p>The app has three main parts:</p>

<ol>
  <li><strong>Controller</strong> - Handles web requests from users</li>
  <li><strong>Service</strong> - Gets weather data from WeatherAPI.com</li>
  <li><strong>Model</strong> - Stores the weather information</li>
</ol>

<h2>Main Features</h2>

<ul>
  <li><strong>Home Page</strong>: A simple welcome page</li>
  <li><strong>Weather Page</strong>: Shows current weather for a city</li>
  <li><strong>Default City</strong>: London (if you don't specify a city)</li>
</ul>

<h2>Code Structure</h2>

<h3>The Main Application</h3>

<pre><code>// This starts the whole application
@SpringBootApplication
public class WeatherApplication {
    public static void main(String[] args) {
        SpringApplication.run(WeatherApplication.class, args);
    }
    
    // This helps us make API calls
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
</code></pre>

<h3>The Controller (Handles Web Requests)</h3>

<pre><code>@Controller
public class WeatherController {
    private final WeatherService weatherService;
    
    // Constructor
    @Autowired
    public WeatherController(WeatherService weatherService) {
        this.weatherService = weatherService;
    }
    
    // Home page
    @GetMapping("/")
    public String home() {
        return "home";
    }
    
    // Weather page
    @GetMapping("/weather")
    public String getWeather(@RequestParam(defaultValue = "London") String location, Model model) {
        // Get weather data and add it to the page
        WeatherResponse weatherData = weatherService.getCurrentWeather(location);
        model.addAttribute("weatherData", weatherData);
        return "weather";
    }
}
</code></pre>

<h3>The Service (Gets Weather Data)</h3>

<pre><code>@Service
public class WeatherService {
    private final RestTemplate restTemplate;
    private final String apiKey;
    private final String baseUrl;
    
    // Constructor
    @Autowired
    public WeatherService(
            RestTemplate restTemplate,
            @Value("${weather.api.key}") String apiKey,
            @Value("${weather.api.base-url}") String baseUrl) {
        this.restTemplate = restTemplate;
        this.apiKey = apiKey;
        this.baseUrl = baseUrl;
    }
    
    // Get current weather for a location
    public WeatherResponse getCurrentWeather(String location) {
        // Build the URL for the API call
        String url = UriComponentsBuilder
                .fromHttpUrl(baseUrl + "/current.json")
                .queryParam("key", apiKey)
                .queryParam("q", location)
                .toUriString();
        
        // Make the API call and return the data
        return restTemplate.getForObject(url, WeatherResponse.class);
    }
}
</code></pre>

<h2>How to Use the App</h2>

<h3>Step 1: Start the App</h3>

<pre><code>./mvnw spring-boot:run</code></pre>

<h3>Step 2: Open in Browser</h3>

<ul>
  <li>Home page: http://localhost:8080/</li>
  <li>Weather for London: http://localhost:8080/weather</li>
  <li>Weather for another city: http://localhost:8080/weather?location=New+York</li>
</ul>

<h2>Setting Up Your Own Version</h2>

<h3>What You Need</h3>

<ul>
  <li>Java 17 or newer</li>
  <li>Maven (for building the project)</li>
  <li>An API key from <a href="https://www.weatherapi.com/">WeatherAPI.com</a></li>
</ul>

<h3>Configuration</h3>

<p>Create file "application-local.properties" where application.properties is located and add your API key</p>

<pre><code>
# Local configuration with sensitive data
weather.api.key=PUT API KEY HERE
</code></pre>

<h2>Common Problems and Solutions</h2>

<h3>"API key not working"</h3>
<ul>
  <li>Make sure you've added your key to application.properties</li>
  <li>Check if you've reached your API call limit</li>
</ul>

<h3>"No weather data showing"</h3>
<ul>
  <li>Check if the city name is spelled correctly</li>
  <li>Make sure your internet connection is working</li>
</ul>

<h2>Want to Add More Features?</h2>

<p>Here are some ideas:</p>

<ol>
  <li><strong>Add a 5-day forecast</strong></li>
  <li><strong>Show weather icons</strong></li>
  <li><strong>Add temperature unit conversion (°C to °F)</strong></li>
  <li><strong>Create a nicer user interface</strong></li>
</ol>

<h2>Contributors</h2>

<ul>
  <li>Max</li>
  <li>Cosmic</li>
</ul>

<hr>

<h2>Glossary for Beginners</h2>

<dl>
  <dt><strong>Spring Boot</strong></dt>
  <dd>A framework that makes it easier to create Java applications</dd>
  
  <dt><strong>API</strong></dt>
  <dd>Application Programming Interface - a way for different software to communicate</dd>
  
  <dt><strong>Controller</strong></dt>
  <dd>Handles web requests and responses</dd>
  
  <dt><strong>Service</strong></dt>
  <dd>Contains business logic and communicates with external services</dd>
  
  <dt><strong>Model</strong></dt>
  <dd>Represents data in the application</dd>
  
  <dt><strong>Endpoint</strong></dt>
  <dd>A specific URL that performs a function in your application</dd>
</dl>