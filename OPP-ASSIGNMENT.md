# java assignment

***

# Roll no 09

***

# name SANA MUNIR

***


package stack;

/**
 *
 * @author HOME
 */
public class Stack {
    public int[] stk=new int[5];
    public int top;

public Stack(){
   
    this.top=-1;
}

public boolean isFull(){
    if(this.top==10-1) {
        return true;
    }
    else {
        return false;
    }
}
public boolean isEmpty(){
    if(this.top==-1) 
    {
        return true;
    }
    else 
    {
        return false;
    }
}
public void push(int num)
{
    if(isFull()==true) 
    {
        System.out.println("stack is full");
    }
    else
    {
        this.top=this.top+1;
        stk[this.top]=num;
    }
}
public int pop(){
    int num = 0;
    if(isEmpty()==true)
    {
        System.out.print("stack is empty, not possible to pop any element");
    }
    else
    {
        System.out.print("pop element=");
        num=this.stk[this.top];
        this.top=this.top-1;
        System.out.print(num + " ");

    }
    return num;
}
public void display(){
    if(isEmpty()==true)
    {
        System.out.println("stack is empty");
    }
    else
    {
        System.out.println("\ndisplay the stack elements:");
        System.out.println("push elements are");
        for(int i=this.top;i>=0;i--) {
            System.out.print(stk[i] + " ");

        }
        System.out.println();
    }
}



    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       
    
    Stack stkObj=new Stack();
    stkObj.push(40);
    stkObj.push(50);
    stkObj.push(60);
    stkObj.display();
    stkObj.pop();
    stkObj.display();
}

        // TODO code application logic here
    }
    
