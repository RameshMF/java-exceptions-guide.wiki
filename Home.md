## What Is an Exception?
An exception is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions.

The term exception is shorthand for the phrase "exceptional event."
## How the Exception Handling Works in Java

* When an _error_ occurs within a method, the method creates an object and hands it off to the runtime system. The object, called an _exception object_, contains information about the _error_, including its _type_ and the _state_ of the program when the error occurred. Creating an exception object and handing it to the runtime system is called throwing an _exception_.

* After a method throws an _exception_, the runtime system attempts to find something to handle it. The set of possible "somethings" to handle the exception is the ordered list of methods that had been called to get to the method where the error occurred. The list of methods is known as the _call stack_ (see the next figure).

* The call stack showing three method calls, where the first method called has the exception handler.

diagram here The call stack.

* The runtime system searches the call stack for a method that contains a block of code that can handle the exception. This block of code is called a _exception handler_. The search begins with the method in which the error occurred and proceeds through the call stack in the reverse order in which the methods were called. When an appropriate handler is found, the runtime system passes the exception to the handler. A _exception handler_ is considered appropriate if the type of the exception object thrown matches the type that can be handled by the handler.

* The _exception handler_ chosen is said to catch the exception. If the runtime system exhaustively searches all the methods on the call stack without finding an appropriate exception handler, as shown in the next figure, the runtime system (and, consequently, the program) terminates.

The diagram here: Searching the call stack for the exception handler.

Let's demonstrate above how exception handling works in Java with a programmatic example.


In this file reading example, we have three _exceptionWithoutHandler(), exceptionWithoutHandler1() and exceptionWithoutHandler2()_ methods are without exception handler methods.
The _exceptionHandler()_ method is exception handler method which has catch() block to handle the exception.
1. Read file from some location, if a file does not exist in given location this code throws IOException and FileNotFoundException.
2. The _exceptionWithoutHandler()_ method don't have exception handler(catch block) to handle this exception.
3. The runtime system searches the call stack for a method that contains a block of code that can handle the exception. This block of code is exist in _exceptionHandler()_ method.

```java
import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.io.IOException;

/**
 * This class demonstrate how Exception Handling Works
 * @author javaguides.net
 *
 */
public class ExceptionHandlingWorks {

	public static void main(String[] args) {
		exceptionHandler();
	}

	private static void exceptionWithoutHandler() throws IOException {
		try (BufferedReader reader = new BufferedReader(new FileReader(new File("/invalid/file/location")))) {
			int c;
			// Read and display the file.
			while ((c = reader.read()) != -1) {
				System.out.println((char) c);
			}
		}
	}

	private static void exceptionWithoutHandler1() throws IOException {
		exceptionWithoutHandler();
	}

	private static void exceptionWithoutHandler2() throws IOException {
		exceptionWithoutHandler1();
	}

	private static void exceptionHandler() {
		try {
			exceptionWithoutHandler2();
		} catch (IOException e) {
			System.out.println("IOException caught!");
		}
	}
}
```
Output:
```
IOException caught!
```



