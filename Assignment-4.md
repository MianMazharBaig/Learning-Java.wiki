**What is an interface:**

Interface looks like class but it is not a class. An interface can have methods and

variables just like the class but the methods declared in interface are by default abstract

. The variables declared in an interface are public, static & final by default.A bicycles behavior

**interface Bicycle**{

void changeCadace( int newValue)

void change Gear ( int newValue)


**Abstract:**

 Abstraction is a process of hiding the implementation details and showing

    only functionality to the user.

    Another way, it shows only important things to the user and hides the internal details

   for example sending sms, you just type the text and send the message. 

   You don't know the internal processing about the message delivery.

   Abstraction lets you focus on what the object does instead of how it does it.

  A class that is declared as abstract is known as abstract class. 

  It needs to be extended and its method implemented. It cannot be instantiated.


**Abstract method:**

 A method that is declared as abstract and does not have implementation is known as abstract method.


***Example of abstract class that has abstract method:-***

In this example, Bike the abstract class that contains only one abstract method run.

   It implementation is provided by the Honda class.
abstract class Bike{

abstract void run();

}

class Honda4 extends Bike{

void run(){System.out.println("running safely..");}

public static void main(String args[]){

Bike obj = new Honda4();
.
obj.run();

}