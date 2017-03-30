# Persistence 
## What is it?
In computer science, persistence refers to the characteristic of state that outlives the process that created it. This is achieved in practice by storing the state as data in computer data storage.
## Why to use it?
Lets explain it with an example. Suppose you have a GUI history username text box. Every user that inserts into this text box need to be saved in a way that in the next time the screen will be load the inserted usernames will be restored. The same scenario for application restart. The solution is saving the state of the application with persistence!
## Persistence in our project
In our project we created an interface that gives simple functionality of storing and restoring info. We use the JAXB- which stand for Java Architecture for XML Binding. With JAXB we can do unmarshalling (reading) XML instance documents into Java content trees, and then marshalling (writing) Java content trees back into XML instance documents.
## How to use it in our project
We will continue with the example of Users and history.
in class that handle the login screen, use DI to get an instance of IPersistentStore
``````java
IPersistentStore persistentStore = InjectionFactory.getInstance(XmlPersistentStore.class);
``````
Create XML template that will store your data. create xml file under Login resource file UsersData.xml.
Add info to it
``````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Users>
    <users>Nirvana</users>
    <users>Radiohead</users>
    <users>Led Zeppelin</users>
</Users>
``````
Next create java class that will hold the users in string array: UsersData.java. Add the annotation path like the example.

``````java
@PersistenceData(relativePath = "/src/main/resources/Login/UsersData.xml")
@XmlRootElement(name = "UsersData")
public class UsersData{
	public String[] users= new String[0];
}
``````

Now you only need to use the stored data, for example to restore data. use it in screen initialize.

``````java
public void screenInitialize() {
	UsersData data= persistentStore .restoreObject(new UsersData(), UsersData.class);
	usersHistoryTextBox.setItems(data.users, 0); 
}
``````
