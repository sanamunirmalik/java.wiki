**NAME SANA MUNIR**

***

**MCS 2ND Semester**

***

**ROLL NO 09**

***

Abstract code

package shape;

abstract class shape {
 
abstract void display();
}
class R extends shape
{


   void display(){

          System.out.println("You are using rectangle class");

   }
}

class C extends shape{
 

   void display(){

          System.out.println("circle class");

   }
}	
class abstractclass{
public static void main(String args[]) {

      Circle obj = new C();

           obj.display();

      Rectangle obj1 = new R();

            obj1.display();

        }
}

***

interface code

package intrface;

interface ll {

void f1();

}
interface ll2{

void f2();
}
class A implements Il,Il2{
@Override

public void f1() {

    System.out.println("welcome java");


}


@Override

public void f2() {

    System.out.println("using interface");

     }

public void f3(){

    System.out.println("OOP");

}
}
class example{

public static void main(String[] args) {

    A  obj;

    obj = new A();

    obj.f1();

    obj.f2();

    }


}
