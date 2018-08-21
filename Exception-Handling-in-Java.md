## What Is an Exception?

Definition: An exception is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions.

The term exception is shorthand for the phrase "exceptional event."

## How Exception Handling Works in Java
This topic is covered on a separate post on How Exception Handling Works in Java


## Three Kinds of Exceptions
Let's look at the three basic categories of exceptions with examples.

1. Checked Exception or Compile Time Exception
1. Error
1. Un-Checked Exception or Runtime Exception

This topic is covered in a separate post on The Three Kinds of Exceptions in Java

## Catching and Handling Exceptions or Exception Handling Keywords in Java

This section describes how to use the three exception handler components — the _try_, _catch_, and _finally_ blocks — to write an exception handler. Then, the _try-with-resources_ statement, introduced in Java SE 7, is explained. The try-with-resources statement is particularly suited to situations that use Closeable resources, such as streams.

This topic is covered in a separate post on Exception Handling Keywords in Java

## Java Exception Hierarchy in Java
The objects that inherit from the _Throwable_ class include direct descendants (objects that inherit directly from the Throwable class) and indirect descendants (objects that inherit from children or grandchildren of the Throwable class).  Throwable has two direct descendants: 
1. Error Class 
1. Exception Class

Read more about Exceptions Hierarchy on Exceptions Hierarchy in Java

## The try with resources Statement
The try-with-resources statement is a try statement that declares one or more resources.

Let's learn below topics about try-with-resources on [The try-with-resources Statement with Examples](http://www.javaguides.net/2018/08/the-try-with-resources-statement-with-examples.html) 
* What is a try-with-resources statement?
* Overview of java.lang.AutoCloseable Interface
* Working of try-with-resources statement with BufferedReader Example
* Resource closing using finally block(Prior to Java SE 7)
* Declare one or more resources in a try-with-resources statement
* Custom Resource object close examples
* try-with-resources Statement with File IO Examples

## How to Create Custom Exceptions

Although Java’s built-in exceptions handle most common errors, you will probably want to create your own exception types to handle situations specific to your applications. This is quite easy to do: just define a subclass of Exception (which is, of course, a subclass of Throwable).

Let's learn below topics about creating our own exception on Guide to Create Custom Exceptions

* Steps to create custom exceptions
* How to create checked custom exceptions with examples?
* How to create an unchecked custom exception with examples?
* More examples

## Advantages of Java Exceptions
* Advantage 1: Separating Error-Handling Code from "Regular" Code
* Advantage 2: Propagating Errors Up the Call Stack
* Advantage 3: Grouping and Differentiating Error Types

Let's understand each advantage of Exceptions on a separate article on Advantages of Java Exceptions

## Java Exception Handling Best Practices
1. Clean up Resources in a Finally Block or Use a Try-With-Resource Statement
2. Throw Specific Exception
3. Do not catch the Exception class rather catch specific subclasses
4. Never catch a Throwable class
5. Always correctly wrap the exceptions in custom exceptions so that stack trace is not lost
6. Catch the most specific exception first
7. Don’t ignore exceptions rather log the exceptions
8. Never throw any exception from finally block
9. Don’t use printStackTrace() statement or similar methods
10. Use finally blocks instead of catch blocks if you are not going to handle the exception
11. Validate user input to catch adverse conditions very early in request processing
12. Throw Exceptions With Descriptive Messages

Learn each exception handling best practices with examples on Java Exception Handling Best Practices



