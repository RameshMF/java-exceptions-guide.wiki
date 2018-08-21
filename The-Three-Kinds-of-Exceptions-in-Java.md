In this article, we will look at the three basic categories of exceptions with examples.

## The Three Kinds of Exceptions
1. Checked Exception or Compile Time Exception
1. Error
1. Un-Checked Exception or Runtime Exception

## Checked Exception or Compile Time Exception
The first kind of exception is the _checked exception_. These are exceptional conditions that a well-written application should anticipate and recover from.
_checked exceptions_ qre checked at compile time. If some code within a method throws a checked exception, then the method must either handle the exception or it must specify the exception using _throws_ keyword.

For example, consider the following Java program that opens the file at location “C:\test\a.txt” and prints the first three lines of it. The program doesn’t compile, because the function _main()_ uses _FileReader()_ and _FileReader()_ throws a checked exception _FileNotFoundException_. It also uses _readLine()_ and _close()_ methods, and these methods also throw checked exception _IOException_

```java
import java.io.*;
 
class Main {
    public static void main(String[] args) {
        FileReader file = new FileReader("C:\\test\\a.txt");
        BufferedReader fileInput = new BufferedReader(file);
         
        // Print first 3 lines of file "C:\test\a.txt"
        for (int counter = 0; counter < 3; counter++) 
            System.out.println(fileInput.readLine());
         
        fileInput.close();
    }
}
```
Output:
```
Exception in thread "main" java.lang.RuntimeException: Uncompilable source code - 
unreported exception java.io.FileNotFoundException; must be caught or declared to be 
thrown
	at Main.main(Main.java:5)
```
To fix the above program, we either needa  to specify list of exceptions using throws, or we need to use try-catch block. We have used throws in the below program. Since _FileNotFoundException_ is a subclass of _IOException_, we can just specify _IOException_ in the throws list and make the above program compiler-error-free.
```java
import java.io.*;
 
class Main {
    public static void main(String[] args) throws IOException {
        FileReader file = new FileReader("C:\\test\\a.txt");
        BufferedReader fileInput = new BufferedReader(file);
         
        // Print first 3 lines of file "C:\test\a.txt"
        for (int counter = 0; counter < 3; counter++) 
            System.out.println(fileInput.readLine());
         
        fileInput.close();
    }
}
```
## Error
The second kind of exception is the error. These are exceptional conditions that are external to the application, and that the application usually cannot anticipate or recover from. 

When a dynamic linking failure or other hard failure in the Java virtual machine occurs, the virtual machine throws an _Error_. Simple programs typically do not catch or throw Errors.

Java library provides different built-in Error classes to handle or report error conditions.
```java
VirtualMachineError
UnknownError
OutOfMemoryError
StackOverflowError
```

## Un-Checked Exception or Runtime Exception

The third kind of exception is the runtime exception. These are exceptional conditions that are internal to the application, and that the application usually cannot anticipate or recover from. These usually indicate programming bugs, such as logic errors or improper use of an API.

Consider the following Java program. It compiles fine, but it throws _ArithmeticException_ when run. The compiler allows it to compile, because _ArithmeticException_ is an unchecked exception.

```java
public class Arithmetic {

	public static void main(String[] args) {

		try {
			int result = 30 / 0; // Trying to divide by zero
		} catch (ArithmeticException e) {
			System.out.println("ArithmeticException caught!");
		}
	}
}
```
Output:
```
java.lang.ArithmeticException: / by zero
	at com.javaguides.exceptions.exceptiondemo.Arithmetic.main(Arithmetic.java:11)
```

Let's consider NullPointerException is another best example for runtime exception. In below example, _Person_ class object is not created using the _new_ keyword but it is just declared with a null value.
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







