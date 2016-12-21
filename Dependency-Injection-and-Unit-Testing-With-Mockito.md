# Dependency Injection and Testing
This is just a quick overview and for more reading about this subject check the following websites  
[Dependency Injection #1](https://www.codeproject.com/Articles/615139/An-Absolute-Beginners-Tutorial-on-Dependency-Inver)    
[Dependency Injection #2](http://www.vogella.com/tutorials/DependencyInjection/article.html)    

## What is Dependency Injection?    
First as the name DI suggest it involves with inject dependencies. A dependency is another object that your class is needed to function correctly. For example if your server module fetch data from a database object we can say that the server has a dependency on the database object. Inject dependency means that a dependency is pushed to your class from the outside instead of creating your dependencies from inside the class.
So when we want to create a class that depended on other objects we need to define the dependencies of that class in a dependency injection container. So now instead of initiating your own class, you request the container to initiate it for you with all of it dependencies.  
## What is it good for?    
DI make our code cleaner, easy to modify and easy to read. By transferring the responsibility of creating your class by yourself to a dependency injection container and change its dependencies only with a configuration class, ones can get more modulating and flexible code. Ideally Java classes should be as independent as possible from other Java classes. This increases the possibility of reusing these classes and to be able to test them independently from other classes.  
## How DI can be good for unit testing?  
If the Java class creates an instance of another class via the new operator, it cannot be used (and tested) independently from this class and this is called a hard dependency. With dependency injection every class define its own other objects that it depended on and not initiate them by itself. With this method you can make unit test for your class and its functionality only!  
### Let’s show an example of how unit testing could be done easier with using DI    
As we said earlier every class gets it is own dependencies from outside. So suppose that we have a class Server that depend on Database service. 

``````java
public class Server {
	private IDatabase database;
	public Server(IDatabase database) {
		this.database = database;
	}	
	Data requestData() {
		database.getData();
	}
}

public interface IDatabase {
	Data getData();
}

public class Database implements IDatabase {
	
	@Override
	Data getData() {
		// do work
	}
}
``````

Now we can use mocking with Mockito framework (that I will demonstrate next) to create a mocke implementation of IDatabase interface and pass it to Server class. In that way we can test the Server class isolated completely from the Database service dependency.

### Mockito framework   
Mock objects (mocks) are objects which behave similar as the real object. But these mocks are not programmed. They are configured to behave in a certain predefined way. Mock is an English word which means to mimic or to imitate.
Let’s go back to the Server and database example. Now our unit test class will look like that:  

``````java
@RunWith(MockitoJUnitRunner.class)
public class ServerUnitTest {

	private Server server;

	@Mock
	private IDatabase database;

	@Before
	public void setup() {
		server = new Server(database);
	}
	
	@Test
	public void ServerRequestDataTest() {
		// Use Mockito to imitate the getData() function and return 
		// dummy data that we can be expected to
		Mockito.when(database.getData()).thanReturn(KnownDataValue);
		
		// Now we are expecting the KnownDataValue and we 
		// testing the requestData() function without to be depended on 
		// the database logic
		assertEquals(KnownDataValue,server.getData());
	}	
}
``````  

### Useful Mockito functions  
Use this when you want to return values from a mock methods  
`when(mock.someMethod()).thenReturn(val);`  
Use this when you want to verify that a mock method was called in the method logic you are testing  
`Mockito.verify(mock).someMethod();`  
For more useful operation check this site  
[Mockito toturial](https://www.tutorialspoint.com/mockito/index.htm)  
### Integrate Mockito to your project:  
Simply add this dependency to your project:

``````xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-all</artifactId>
    <version>2.0.2-beta</version>
</dependency>
 ``````  

## **Integrate and use DI**  
For DI we going to use Guice service by google. Add this dependency to your project:  
   
``````xml
<dependency>
    <groupId>com.google.inject</groupId>
    <artifactId>guice</artifactId>
    <version>4.1.0</version>
</dependency>
 ``````  

### To use DI just follow this example:  
I will use the server-database example, so if you skipped it, return and read it.  

``````java
public class ServerModule extends AbstractModule {
  @Override 
  protected void configure() {

     /*
      * This tells Guice that whenever it sees a dependency on a IDatabase,
      * it should satisfy the dependency using a Database.
      */
    bind(IDatabase.class).to(Database.class);
  }
}

public static void main(String[] args) {
    /*
     * Guice.createInjector() takes your Modules, and returns a new Injector
     * instance. Most applications will call this method exactly once, in their
     * main() method.
     */
    Injector injector = Guice.createInjector(new ServerModule());

    /*
     * Now that we've got the injector, we can build objects.
     */
    Server server = injector.getInstance(Server.class);
    ...
}
``````  

For more info check the GitHub project 
[Guice](https://github.com/google/guice/wiki)  
