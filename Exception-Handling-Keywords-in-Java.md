There are five keywords used in Java for exception handling.
1. try
1. catch
1. throw
1. throws
1. finally

## try Block
Enclose the code that might throw an exception within a _try_ block. If an exception occurs within the try block, that exception is handled by an exception handler associated with it. The try block contains at least one catch block or finally block.

### Syntax of java try-catch
```java
try{  
//code that may throw exception  
}catch(Exception_class_Name ref){}  
```
### Syntax of try-finally block
```java
try{  
//code that may throw exception  
}finally{}  
```
### Nested try block
The try block within a try block is known as nested try block in java.

**Why use nested try block?**

Sometimes a situation may arise where a part of a block may cause one error and the entire block itself may cause another error. In such cases, exception handlers have to be nested.
```java
public class NestedTryBlock {
 
         public static void main(String args[]) {
                 try {
                          try {
                                   System.out.println(" This gives divide by zero error");
                                   int b = 39 / 0;
                          } catch (ArithmeticException e) {
                                   System.out.println(e);
                          }
 
                          try {
                                   System.out.println(" This gives Array index out of bound exception");
                                   int a[] = new int[5];
                                   a[5] = 4;
                          } catch (ArrayIndexOutOfBoundsException e) {
                                   System.out.println(e);
                          }
 
                          System.out.println("other statement");
                 } catch (Exception e) {
                          System.out.println("handeled");
                 }
 
                 System.out.println("normal flow..");
         }
}
```
## catch Block
Java catch block is used to handle the Exception. It must be used after the try block only.
You can use multiple catch block with a single try.

Syntax:
```java
try
{
      //code that cause exception;
}
catch(Exception_type  e)
{
      //exception handling code
}
```

### catch Block Examples
Let's demonstrate the usage of catch block using ArithmeticException type.

Example 1: ArithmeticException exception Example
```java
public class Arithmetic {

	public static void main(String[] args) {

		try {
			int result = 30 / 0; // Trying to divide by zero
		} catch (ArithmeticException e) {
			System.out.println("ArithmeticException caught!");
		}
		System.out.println("rest of the code executes");
	}
}
```
Output:
```
ArithmeticException caught!
rest of the code executes
```
Example 2: ArrayIndexOutOfBoundsException exception Example
```java
public class ArrayIndexOutOfBounds {

    public static void main(String[] args) {

        int[] nums = new int[] { 1, 2, 3 };

        try {
            int numFromNegativeIndex = nums[-1]; // Trying to access at negative index
            int numFromGreaterIndex = nums[4]; // Trying to access at greater index
            int numFromLengthIndex = nums[3]; // Trying to access at index equal to size of the array
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("ArrayIndexOutOfBoundsException caught");
        }

        System.out.println("rest of the code executes");
    }

}
```


If you have to perform different tasks at the occurrence of different Exceptions, use java multi catch block.

Let's see a simple example of java multi-catch block.
### Multi-catch Block
```java
public class TestMultipleCatchBlock {
	public static void main(String args[]) {
		try {
			int a[] = new int[5];
			a[5] = 30 / 0;
		} catch (ArithmeticException e) {
			System.out.println("task1 is completed");
		} catch (ArrayIndexOutOfBoundsException e) {
			System.out.println("task 2 completed");
		} catch (Exception e) {
			System.out.println("common task completed");
		}

		System.out.println("rest of the code...");
	}
}
```
### Catching More Than One Type of Exception with One Exception Handler
In Java SE 7 and later, a single catch block can handle more than one type of exception. This feature can reduce code duplication and lessen the temptation to catch an overly broad exception.

In the catch clause, specify the types of exceptions that block can handle, and separate each exception type with a vertical bar (|):
```java
catch (IOException|SQLException ex) {
    logger.log(ex);
    throw ex;
}
```
## throw Keyword 

The Java throw keyword is used to explicitly throw an exception.

We can throw either checked or uncheked exception in java by throw keyword. The throw keyword is mainly used to throw custom exception. 

Let's create custom exception _ResourceNotFoundException_ and use _throw_ keyword is used to explicitly throw an exception.

```java
package com.javaguides.exceptions.examples;

public class TestResourceNotFoundException {
	public static void main(String[] args) throws ResourceNotFoundException {
		ResourceManager manager = new ResourceManager();
		manager.getResource(0);
	}

}

class Resource {
	private int id;

	public Resource(int id) {
		super();
		this.id = id;
	}

}

class ResourceManager {
	public Resource getResource(int id) throws ResourceNotFoundException {
		if (id == 10) {
			new Resource(id);
		} else {
			throw new ResourceNotFoundException("Resource not found with id ::" + id);
		}
		return null;
	}
}

class ResourceNotFoundException extends Exception {
    private static final long serialVersionUID = 1L;

    public ResourceNotFoundException(Object resourId) {
        super(resourId != null ? resourId.toString() : null);
    }
}
```
Output:
```
Exception in thread "main" com.javaguides.exceptions.examples.ResourceNotFoundException: Resource not found with id ::0
	at com.javaguides.exceptions.examples.ResourceManager.getResource(TestResourceNotFoundException.java:26)
	at com.javaguides.exceptions.examples.TestResourceNotFoundException.main(TestResourceNotFoundException.java:6)
```
Note that we have used below code to demonstrate usage of _throw_ keyword. 
```java
throw new ResourceNotFoundException("Resource not found with id ::" + id);
```
## throws Keyword
The Java throws keyword is used to declare an exception. It gives an information to the programmer that there may occur an exception so it is better for the programmer to provide the exception handling code so that normal flow can be maintained.

Exception Handling is mainly used to handle the checked exceptions. If there occurs any unchecked exception such as NullPointerException, it is programmers fault that he is not performing check up before the code being used.

### Syntax of java throws
```java
return_type method_name() throws exception_class_name{  
//method code  
}  
```

We declare only checked exception using a _throws_ keyword. Let's see an example to demonstrate the usage of a _throws_ keyword.

Basically, whenever exception arises there two cases, either you should handle the exception using try/catch or you declare the exception i.e. specifying throws with the method.

### throws Keyword Example
Note that _exceptionWithoutHandler(), exceptionWithoutHandler1() and exceptionWithoutHandler2()_ methods uses throws keyword to declare exception.
```java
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
## finally Block

* Java finally block is a block that is used to execute important code such as closing connection, stream etc.
* Java finally block is always executed whether an exception is handled or not.
* Java finally block follows try or catch block.
* Finally block in java can be used to put "cleanup" code such as closing a file, closing connection etc.
* For each try block there can be zero or more catch blocks, but only one finally block.
* The finally block will not be executed if program exits(either by calling System.exit() or by causing a fatal error that causes the process to abort).

### finally Block Example
Example 1: In this example, we have used FileInputStream to read the simple.txt file. After reading file the resource FileInputStream should be closed by using finally block.

```java
public class FileInputStreamExample {
	public static void main(String[] args) {

		FileInputStream fis = null;
		try {
			File file = new File("sample.txt");
			fis = new FileInputStream(file);
			int content;
			while ((content = fis.read()) != -1) {
				// convert to char and display it
				System.out.print((char) content);
			}
		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			if(fis != null){
				try {
					fis.close();
				} catch (IOException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
		}
	}
}
```
Example 2:  When we use JDBC connection to communcate with database . The resource that we have used are ResultSet, Statement, and Connection (in that order) should be closed in a finally block when you are done with them, something like that:
```java
Connection conn = null;
PreparedStatement ps = null;
ResultSet rs = null;

try {
    // Do stuff
    ...

} catch (SQLException ex) {
    // Exception handling stuff
    ...
} finally {
    if (rs != null) {
        try {
            rs.close();
        } catch (SQLException e) { /* ignored */}
    }
    if (ps != null) {
        try {
            ps.close();
        } catch (SQLException e) { /* ignored */}
    }
    if (conn != null) {
        try {
            conn.close();
        } catch (SQLException e) { /* ignored */}
    }
}
```