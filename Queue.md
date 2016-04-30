# NAME SANA MUNIR
# ROLL NO 09

***

package assignment;

/**
 *

 * @author HOME


 */

public class queue {
   
int []q=new int[10];

    int front;

    int rear;

 //construtor

  public queue(){

     this.front = -1;

     this.rear =  -1;
      }

  //method

 void enque(int n){

     if(front == -1)

         front = 0;

         if(rear == 10-1 )

         System.out.println("queue is full so enque not possible");

     else

         {rear ++;

         this.q[rear]=n;
 }

 }

  public int deque(){

    int n = 0;

    if(front == -1)
{

    System.out.print("queue Empty");

}

else

{

    n=q[front];

    front ++;

    System.out.println("\n dequeue num is:="+n+"\n");

}

  return n;

}
 void disply(){

       if(this.front == -1 )

         System.out.println("queue is empty");

     else

         for( int i = front ; i < rear ; i++ )

             System.out.print(q[i]+" ");
         }
    /**
     * @param args the command line arguments
     */

    public static void main(String[] args) {

         queue obj=new queue();

            obj.enque(2);

            obj.enque(61);

            obj.enque(33);

            obj.enque(54);

            obj.enque(90);
       
         
            obj.disply();

            obj.deque();
          
            obj.disply();
    }
        // TODO code application l    
    
}
