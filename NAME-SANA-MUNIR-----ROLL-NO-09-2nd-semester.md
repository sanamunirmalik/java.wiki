**#  NAME    SANA MUNIR**
**MCS 2ND   SEMESTER** 
***

 **ROLL NO  09**
***


**CLASS**
***

A class is nothing but a blueprint or a template for creating different objects which defines its properties and behaviors. Java class objects exhibit the properties and behaviors defined by its class. A class can contain fields and methods to describe the behavior of an object.
Methods are nothing but members of a class that provide a service for an object or perform some business logic. Java fields and member functions names are case sensitive. Current states of a class’s corresponding object are stored in the object’s instance variableLocal Classes
**LOCAL AND CLASS VARIABLES**
***

**LOCAL VARIABLES**
***

 Local variables are created when the method, constructor or block is entered and the variable will be destroyed once it exits the method, constructor or block.Access modifiers cannot be used for local variables.Local variables are visible only within the declared method, constructor or block.Local variables are implemented at stack level internally.
**CLASS VARIABLES**
***

Class variables also known as static variables are declared with the static keyword in a class, but outside a method, constructor or a block.There would only be one copy of each class variable per class, regardless of how many objects are created from it.Static variables are rarely used other than being declared as constants. Constants are variables that are declared as public/private, final and static.
** Constant variables**
***
 never change from their initial value.Static variables are stored in static memory. It is rare to use static variables other than declared final and used as either public or private constants.Static variables are created when the program starts and destroyed when the program static.
Default values are same as instance variables. For numbers, the default value is 0; for Booleans, it is false; and for object references, it is null. Values can be assigned during the declaration or within the constructor. Additionally values can be assigned in special static initializer blocks.
**Static variables** can be accessed by calling with the class name ClassName.VariableName.

**Constructor in java**
***

 is a special type of method that is used to initialize the object.
Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.
When declaring class variables as public static finaConstructor in Java
Does constructor perform other task instead initialization
Constructor in java is a special type of method that is used to initialize the object.Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.
Rules for creating java constructor
There are basically two rules defined for the constructor.
Constructor name must be same as its class name
Constructor must have no explicit return type
**Types of java constructors**
***


There are two types of constructors:

**Java Default Constructor**

***

A constructor that have no parameter is known as default constructor.
Syntax of default constructor:


**default constructor**

***
  

**Java parameterized constructor**
***

A constructor that have parameters is known as parameterized constructor.
Why use parameterized constructor?
Parameterized constructor is used to provide different values to the distinct objects.
**MODIFIRES**
***

 Modifiers are keywords that you add to those definitions to change their meanings. The Java language has a wide variety of modifiers, including the following: Java Access Modifiers Non Access Modifiers To use a modifier, you include its keyword in the definition of a class, method, or variable. 

** ACCESS MODIFIRES**
***

Access Control Modifiers: Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are: Visible to the package, the default. No modifiers are needed. Visible to the class only (private). Visible to the world (public). Visible to the package and all subclasses (protected).
**NON ACCESS MODIFIRES**
***

 Non Access Modifiers: Java provides a number of non-access modifiers to achieve many other functionality. The static modifier for creating class methods and variables The final modifier for finalizing the implementations of classes, methods, and variables. The abstract modifier for creating abstract classes and methods. The synchronized and volatile modifiers, which are used for threads.
**GETTER AND SETTERS**
***

 getter is just a method getting a private field and setter is setting a new field.

	In Java getters and setters are completely ordinary functions. The only thing that makes them getters or setters is convention
The reason for using getters and setters instead of making your members public is that it makes it possible to change the implementation without changing the interface. Also, many tools and toolkits that use reflection to examine objects only accept objects that have getters and setters. 

****
