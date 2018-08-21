The Java throw keyword is used to explicitly throw an exception.

We can throw either checked or uncheked exception in java by throw keyword. The throw keyword is mainly used to throw custom exception.

The syntax of java throw keyword is given below.
```
throw exception;
```
Let's see the example of throw FileNotFoundException.
```java
throw new FileNotFoundException("File not found error);  
```
## Java throw keyword Example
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