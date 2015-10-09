abstract class in java.
A class that is declared with the keyword abstract is known as abstract class in java. It can have abstract and non-abstract methods. Abstraction is a process of hiding the implementation details and showing only functionality to the users.Another way it shows only important things to the users and hide internal details. Forexample sending sms you just type the text and send the message.You don't know the internal processing about the message delivery.

abstract method.
An abstract class is a class that is declared abstractit may or may not include abstract methods. Abstract classes cannot be instantiated, but they can be subclassed.
example.
abstract class Shape
{
      public static float pi = 3.142; 
      protected float height;
      protected float width;

      abstract float area();

class Square extends Shape
{
      Square(float h, float w)
      {
             height = h;
             width = w;
      }

      float area()
      {
              
            return height * width;
       }
}
what is interface?
An interface is a blueprint of class.It has static constant and abstract method only. The interface in java is a mechanism to achieve fully abstraction and multiple inheritance in java. There can be only abstract methods in the java interface not method body.
interface Parent
{
void show();
}

class Child implements Parent
{
public void show() 
{
System.out.println("Child");
}

      
       