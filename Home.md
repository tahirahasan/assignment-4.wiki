                          abstract class in java.
a class which is declared  abstrct key word is called abstract class in java,
and abstract method is declared and does not have to implemetation is known as abstract. It can have abstract and non abstract methods.
  Abstraction is a process of hiding the implementation details and showing only functionality to the  user.
 Another way, it shows only important things to the user and hides the internal details. 
 Ways to achieve Abstraction

.

Syntax:

Abstract class class_name{ }

Example:

abstract class Car{

abstract void run();

}

class Honda extends Car

{

void run()

{

System.out.println("running very fast");

}

public static void main(String args[]){

Car obj = new Honda();

obj.run();

}
}

Interface in Java:

An interface is a reference type, similar to a class, that can contain only constants, method signatures, default methods, static methods, and nested types. Method bodies exist only for default methods and static methods. Interfaces cannot be instantiated.They can only be implemented by classes or extended by other interfaces.

Example:

interface PrintTable{

void PrintTable();

}

class Table implements PrintTable{

public void PrintTable(){

int a=2;

for(int i=1;i<10;i++)

{

System.out.println(a+" * " + i + " = "+a * i);

}

public static void main(String args[]){

Table obj = new Table();

obj.PrintTable();

}