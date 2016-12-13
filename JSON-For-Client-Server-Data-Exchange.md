# **JSON**
## **What is JSON**
JSON stands for JavaScript Object Notation. JSON is a data format that is easy for humans to read and write and easy for machines to "understand". JSON is a lightweight format that is used for data interchanging.
## **Why we choose JSON**
In our project we use Client Server model. There is the market server that run all the logic behind the scene, and there are clients such as manager, workers and costumers that read and write info to the server. 
Because of those needs we choose JSON for our Client Server Data Exchange. JSON support the following:
* JSON format is used for serializing and transmitting structured data over network connection.
* It is primarily used to transmit data between a server and web applications.
* Web services and APIs use JSON format to provide public data.
* It can be used with modern programming  

## **How we use JSON**
### Client-Server Side
For the Client-Server communication we use the [Gson Library](https://github.com/google/gson).
Gson made by google, designed to "convert Java Objects into JSON and back".
We chose Gson for that purpose exactly, mainly because it's using simplicity.
* An example which demonstrates the using of Gson on our type - `BasicCommonClasses.CatalogProduct` object:
```java
import org.junit.Test;
import com.google.gson.Gson;
import BasicCommonClasses.*;
public class CatalogProductDemonstration {
	@Test public void CatalogProductDemonstration(){
		Gson gson = new Gson(); // Or use new GsonBuilder().create();
		Manufacturer man = new Manufacturer(11,"Osem");
		CatalogProduct cp = new CatalogProduct(11, "Bamba", null, man, "", 12, null);
		String json = gson.toJson(cp); // serializes target to Json
		System.out.println(json);
		System.out.println(gson.toJson(gson.fromJson(json, CatalogProduct.class)));
	}
}
```

The result (After run the method as junit):
```json
{"barcode":11,"name":"Bamba","manufacturer":{"id":11,"name":"Osem"},"description":"","price":12.0}
{"barcode":11,"name":"Bamba","manufacturer":{"id":11,"name":"Osem"},"description":"","price":12.0}
```

### SQL DB-Server Side
`\\TODO:`
Need to decide how to use JSON on that side. 

# **References**
[What is json and why would i use it](http://stackoverflow.com/questions/383692/what-is-json-and-why-would-i-use-it?rq=1)  
[JSON tutorial](https://www.tutorialspoint.com/json/index.htm)    
[Gson Library - Github](https://github.com/google/gson).