All objects within the Java exception class hierarchy extend from the Throwable superclass. Only instances of Throwable (or an inherited subclass) are indirectly thrown by the Java Virtual Machine (JVM), or can be directly thrown via a throw statement. Additionally, only Throwables (or an inherited subclass) can be caught via a catch statement.

The objects that inherit from the Throwable class include direct descendants (objects that inherit directly from the Throwable class) and indirect descendants (objects that inherit from children or grandchildren of the Throwable class).  Throwable has two direct descendants: 
1. Error Class 
1. Exception Class

The figure below illustrates the class hierarchy of the Throwable class and its most significant subclasses.

Diagram here

1. Error Class 

## Error Class
When a dynamic linking failure or other hard failure in the Java virtual machine occurs, the virtual machine throws an Error. Simple programs typically do not catch or throw Errors.

The figure below illustrates the class hierarchy of Error Class.

Diagram here

## Exception Class
Most programs _throw_ and _catch_ objects that derive from the _Exception_ class. An Exception indicates that a problem occurred, but it is not a serious system problem. Most programs you write will _throw_ and _catch_ Exceptions as opposed to Errors.

The Java platform defines the many descendants of the Exception class. These descendants indicate various types of exceptions that can occur. 

The figure below illustrates the class hierarchy of the Exception Class.

Diagram here

**Exception Class Example:**

FileNotFoundException and IOExeption exceptions are good examples for Exception class. In this example, we will use the _FileNotFoundException_ exception to demonstrate the usage of the _Exception_ class.

In this example, FileReader class try to read a file from an invalid location will throw FileNotFoundException exception.

```java
public class FileNotFoundExceptionExample {
    public static void main(String[] args) {
        
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new FileReader(new File("/invalid/file/location")));
        } catch (FileNotFoundException e) {
            System.err.println("FileNotFoundException caught!");
        }
    }
}
```
Output:
```
FileNotFoundException caught!
```
### RuntimeException Class
One Exception subclass, _RuntimeException_, is reserved for exceptions that indicate an incorrect use of an API. An example of a runtime exception is _NullPointerException_, which occurs when a method tries to access a member of an object through a null reference.

The figure below illustrates the class hierarchy of the RuntimeException Class.

Diagram here

**RuntimeException Example:**

Let's consider NullPointerException is best example for runtime exception. In below example, _Person_ class object is not created using the _new_ keyword but it is just declared with a null value.
Now we are trying to access _personName_ field value on null reference so JVM will throw _NullPointerException_ exception here. 

```java
public class NullPointerExceptionExample {

    public static void main(String[] args) {

        Person personObj = null;

        try {
            String name = personObj.personName; // Accessing the field of a null object
            personObj.personName = "Jon Doe"; // Modifying the field of a null object
        } catch (NullPointerException e) {
            System.err.println("NullPointerException caught!");
        }

    }
}

class Person {

    public String personName;

    public String getPersonName() {
        return personName;
    }

    public void setPersonName(String personName) {
        this.personName = personName;
    }

}
```
Output:
```
NullPointerException caught!
```