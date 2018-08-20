As stated earlier, when an exception is raised an exception object is getting created. Java Exceptions are hierarchical and inheritance is used to categorize different types of exceptions. Throwable is the parent class of Java Exceptions Hierarchy and it has two child objects – _Error_ and _Exception_. Exceptions are further divided into _checked exceptions_ (compile-time exception)and u_nchecked exceptions_ (runtime exception).

## Checked Exception or Compile Time Exception
The first kind of exception is the _checked exception_. These are exceptional conditions that a well-written application should anticipate and recover from.

For example, suppose an application prompts a user for an input file name, then opens the file by passing the name to the constructor for _java.io.FileReader_. Normally, the user provides the name of an existing, readable file, so the construction of the _FileReader_ object succeeds, and the execution of the application proceeds normally. But sometimes the user supplies the name of a nonexistent file, and the constructor throws _java.io.FileNotFoundException_. A well-written program will catch this exception and notify the user of the mistake, possibly prompting for a corrected file name. 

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
To fix the above program, we either need to specify list of exceptions using throws, or we need to use try-catch block. We have used throws in the below program. Since _FileNotFoundException_ is a subclass of _IOException_, we can just specify _IOException_ in the throws list and make the above program compiler-error-free.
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
## Un-Checked Exception or Runtime Exception

The third kind of exception is the runtime exception. These are exceptional conditions that are internal to the application, and that the application usually cannot anticipate or recover from. These usually indicate programming bugs, such as logic errors or improper use of an API.

For example, consider the application described previously that passes a file name to the constructor for _FileReader_. If a logic error causes a null to be passed to the constructor, the constructor will throw _NullPointerException_. The application can catch this exception, but it probably makes more sense to eliminate the bug that caused the exception to occur. Runtime exceptions are those indicated by _RuntimeException_ and its subclasses.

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
## Error
The second kind of exception is the error. These are exceptional conditions that are external to the application, and that the application usually cannot anticipate or recover from. 

For example, suppose that an application successfully opens a file for input, but is unable to read the file because of a hardware or system malfunction. The unsuccessful read will throw _java.io.IOError_. The hardware failure, JVM crash or out of memory error best are examples.



