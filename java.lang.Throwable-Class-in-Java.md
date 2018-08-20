The _Throwable_ class is the superclass of all _errors_ and _exceptions_ in the Java language. Only objects that are instances of this class (or one of its subclasses) are thrown by the _Java Virtual Machine_ or can be thrown by the Java _throw_ statement. Similarly, only this class or one of its subclasses can be the argument type in a _catch_ clause.

Instances of two subclasses, _Error_ and _Exception_, are conventionally used to indicate that exceptional situations have occurred. Typically, these instances are freshly created in the context of the exceptional situation so as to include relevant information (such as stack trace data).

## _Throwable_ class Declaration
Following is the declaration for java.lang.Throwable class −
```java
public class Throwable
   extends Object
      implements Serializable
```
## _Throwable_ class Constructors
* _Throwable()_ - Constructs a new throwable with null as its detail message.
* _Throwable(String message)_ - Constructs a new throwable with the specified detail message.
* _Throwable(String message, Throwable cause)_ - Constructs a new throwable with the specified detail message and cause.
* _protected Throwable(String message, Throwable cause, boolean enableSuppression, boolean writableStackTrace)_ - Constructs a new throwable with the specified detail message, cause, suppression enabled or disabled, and writable stack trace enabled or disabled.
* _Throwable(Throwable cause)_ - Constructs a new throwable with the specified cause and a detail message of _(cause==null ? null : cause.toString())_ (which typically contains the class and detail message of cause).

## _Throwable_ class Methods
* _void	addSuppressed(Throwable exception)_ - Appends the specified exception to the exceptions that were suppressed in order to deliver this exception.
* _Throwable	fillInStackTrace()_ - Fills in the execution stack trace.
* _Throwable	getCause()_ - Returns the cause of this throwable or null if the cause is nonexistent or unknown.
* _String	getLocalizedMessage()_ - Creates a localized description of this throwable.
* _String	getMessage()_ - Returns the detail message string of this throwable.
* _StackTraceElement[]	getStackTrace()_ - Provides programmatic access to the stack trace information printed by printStackTrace(). 
* _Throwable[]	getSuppressed()_ - Returns an array containing all of the exceptions that were suppressed, typically by the try-with-resources statement, in order to deliver this exception.
* **Throwable	initCause(Throwable cause)** - Initializes the cause of this throwable to the specified value.
* _void	printStackTrace()_ - Prints this throwable and its backtrace to the standard error stream.
* _void	printStackTrace(PrintStream s)_ - Prints this throwable and its backtrace to the specified print stream.
* _void	printStackTrace(PrintWriter s)_ - Prints this throwable and its backtrace to the specified print writer.
* _void	setStackTrace(StackTraceElement[] stackTrace)_ - Sets the stack trace elements that will be returned by getStackTrace() and printed by printStackTrace() and related methods.
* _String	toString()_ - Returns a short description of this throwable.

## _Throwable_ class Example

```java
public class ThrowableExample {
	public static void main(String[] args) {
		try{
			throwException(null);	
		}catch (Throwable e) {
			System.out.println(e.getMessage());
			System.out.println(e.getLocalizedMessage());
			System.out.println(e.getClass());
		}
	}
	
	private static void throwException(String str) throws Throwable{
		if(str == null){
			throw new Throwable("String is null.");
		}
	}
}
```