                           

Roll-No                  12

Course                           Object Oriented Programming

Submitted To,               Mr. Akhter Wahab

Submitted By                Saba Akram

Semester                        2nd (Second)


 




             (MODIFIER AND CONSTRUCTOR IN JAVA)
1)	Modifier:
Modifiers are keywords that you add to those definitions to change their meanings. The Java language has a wide variety of modifiers, including the following:
•	Java Access Modifiers
•	Non Access Modifiers
To use a modifier, you include its keyword in the definition of a class, method, or variable. The modifier precedes the rest of the statement.
Java Access Modifier:
Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are:
•	Visible to the package, the default. No modifiers are needed.
•	Visible to the class only (private).
•	Visible to the world (public).
•	Visible to the package and all subclasses (protected).
i)Private:
Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself. Private access modifier is the most restrictive access level. Class and interfaces cannot be private.
Variables that are declared private can be accessed outside the class if public getter methods are present in the class.e.g
Public class logger {
Private string format;
Public string get format (){
Return this .format;
}
Public void set format (string format){
 this .format;
}      }
In the above class formate modefire is the private veriable ,so the other classes cannot access /retrieve the formate variable directly. But it can be made possible by using two methods, getFormate() return the value of formate. And setFormate() is use to set the value.
ii)Public:
A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe. e.g
Following function uses public access control;
public static void main(string args[]) {
//
}
iii)Protected:
Variables, methods and constructors which are declared protected in a superclass can be accessed only by the subclasses in other package or any class within the package of the protected members' class.
For example , following are two packages pack and mypack. The A class of pack package is public, so can be accessed from outside the package. But msg method of this package is declared as protected, so it can be accessed from outside the class only through inheritance.
Package pack;
Public classA{
Protected void msg(){System.out.println(“Hello”);} }
Package mypack;
Import pack.*;
Class B extends A{
Public static void main(string args[]){
B obj=new B();
Obj.msg();
} }


Non Access Modifiers:
Java provides a number of non-access modifiers to achieve many other functionality.
•	The static modifier for creating class methods and variables
•	The final modifier for finalizing the implementations of classes, methods, and variables.
•	The abstract modifier for creating abstract classes and methods.
•	The synchronized and volatile modifiers, which are used for threads.
i)Static:
These methods are defined using 'static' keyword.
Class variables and also class methods ( static methods ) can be accessed using class name.
For example:
className . staticMethodName( );
Static methods can directly access to other static members in the class.
But non static members can't access to static methods.
Public class Obj{
int x;
static int y=10;
Public static void main(string args[]){
Obj.test();    //static methods are called using class names
}
Public static void test(){
System.out.println(y)  ;
}
      }
ii)Final:
Final modifier is used to declare a field as final i.e. it prevents its content from being modified. Final field must be initialized when it is declared.
For example:
Class cloth{
Final int MAX_PRICE=999;   //final variable
Final int MIN_PRICE=699;     
Final void display()      // final method
{   
System.out.println(“Maximumprice is”+MAX_PRICE);
System.out.println(“Minimumprice is”+MIN_PRICE);
}
  }
A class can also be declared as final. A class declared as final cannot be inherited.  Method declared as final can be inherited but  cannot be override(redefine) it.

iii)Abstract:
Abstract is a non accessible modifier used for creating abstract classes and abstract methods.
Example : public abstract void method();
iv)Synchronized:
synchronized  modifires are applicable to the methods.Synchronized  methods are accessed by only one thread at a time.
v)Native:
Native modifier are applicable to methods.Native method indicates that a method is implemented on a platform dependant code.
Constructors:
Constructor is a special type of method that is used to initialize the object. Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor. There are basically two rules defined for the constructor.
1.	Constructor name must be same as its class name
2.	Constructor must have no explicit return type
There are two types of constructors:
1.	Default constructor (no-arg constructor)
2.	Parameterized constructor
Default Constructors:
A constructor that have no parameter is known as default constructor. In the following example, we are creating the no-arg constructor in the Bike class. It will be invoked at the time of object creation. Default constructor provides the default values to the object like 0, null etc. depending on the type.
Class Bike1{
Bike1(){System.out.println(“Bike is created”);}
Public Static void main(string args[]){
Bike1 b=new Bike1();
}
      }
Parameterized Constructors:
A constructor that have parameters is known as parameterized constructor. Parameterized constructor is used to provide different values to the distinct objects. In this example, we have created the constructor of Student class that have two parameters. We can have any number of parameters in the constructor.
Class Student4{
  Int id;
String name;
Student4(int i,string n){
id=i;
name=n;
}
Void display(){System.out.println(id+” “+name);}
Public static void main(string args[]){
Student4 s1=new Student4(111,“Ali”);
     s1.display();  
     s2.display(); 
}
       }
Following is the some difference in constructuors and methods:
Constructor is used to initialize the state of an object, while method is used to expose behaviour of an object.
Methods have return type but constructors have not return type. Constructor is invoked implicitly,while methods are invoked explicitly. Constructor name must be same as the class name but method name may or may not be same as class name.

 --------------------------------------------------------------------------------------
