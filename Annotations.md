* **@RequestMapping** The annotation is used to map web requests to Spring Controller methods.
* [Link 1](https://springframework.guru/spring-requestmapping-annotation/) 
* [Link 2](https://www.baeldung.com/spring-requestmapping) 
***
* **@RestController** It's a convenience annotation that combines @Controller and @ResponseBody – which eliminates the need to annotate every request handling method of the controller class with the @ResponseBody annotation.
* [Link 1](https://www.baeldung.com/spring-controller-vs-restcontroller)
* [Link 2](https://www.journaldev.com/21536/spring-restcontroller)
***
* **@RequestBody** annotation maps the HttpRequest body to a transfer or domain object, enabling automatic deserialization of the inbound HttpRequest body onto a Java object.
* **@ResponseBody** annotation tells a controller that the object returned is automatically serialized into JSON and passed back into the HttpResponse object.
* [Link 1](https://www.baeldung.com/spring-request-response-body)
* [Link 2](https://www.javadevjournal.com/spring/spring-request-response-body)
***
 * **@PostMapping**
* **@GetMapping**
* **@DeleteMapping**
* **@PutMapping**
* [Link 1](https://howtodoinjava.com/spring5/webmvc/controller-getmapping-postmapping/)
***
* **@ResponseStatus** set the status code of an HTTP response.
* [Link 1](https://www.baeldung.com/spring-response-status)
***
* **@PathVariable** 
* **@RequestParam**
* [Link 1](https://www.journaldev.com/3358/spring-requestmapping-requestparam-pathvariable-example)
***
* **<mark>@Autowired</mark>** A new style of Dependency Injection driven by @Autowired Annotations. This annotation allows Spring to resolve and inject collaborating beans into your bean.
* [Link 1](https://www.baeldung.com/spring-autowire)
***
* **<mark>@Qualifier</mark>**
***
* **@Configuration** annotation indicates that a class declares one or more @Bean methods and may be processed by the Spring container to generate bean definitions and service requests for those beans at runtime.
***
* **@ComponentScan** Using component scan is one method of asking Spring to detect Spring-managed components. Spring needs the information to locate and register all the Spring components with the application context when the application starts.Spring can auto scan, detect, and instantiate components from pre-defined project packages. Spring can auto scan all classes annotated with the stereotype annotations @Component, @Controller, @Service, and @Repository
***


* **@Repository** It catch persistence specific exceptions and rethrow them as one of Spring’s unified unchecked exception.
* [Link 1](https://www.baeldung.com/spring-component-repository-service)
* [Link 2](https://www.journaldev.com/21460/spring-repository-annotation)
***

* **@NotNull** a constrained CharSequence, Collection, Map, or Array is valid as long as it's not null, but it can be empty
* **@NotEmpty** a constrained CharSequence, Collection, Map, or Array is valid as long as it's not null and its size/length is greater than zero
* **@NotBlank** a constrained String is valid as long as it's not null and the trimmed length is greater than zero
* [Link 1](https://www.baeldung.com/java-bean-validation-not-null-empty-blank)
***
* **@JsonIgnore** 
* **@JsonProperty**
* [Link 1](https://www.baeldung.com/jackson-annotations)
***
* **@Service** Spring @Service annotation is a specialization of @Component annotation. Spring Service annotation can be applied only to classes. It is used to mark the class as a service provider. Spring @Service annotation is used with classes that provide some business functionalities. We mark beans with @Service to indicate that it's holding the business logic. 
* [Link 1](https://www.baeldung.com/spring-component-repository-service)
* [Link 2](https://www.journaldev.com/21435/spring-service-annotation)
***
* **@PreAuthorize** Spring Method Security
* [Link 1](https://www.baeldung.com/spring-security-method-security)
* [Link 2](https://github.com/farrelmr/introtospringdatarest/releases/tag/5.0.0)
