## **prime no in java**

package prime;

import java.util.Scanner;

public class Prime {  
    public static void main(String[] args) {
  //  Scanner a = new Scanner(System.in);
  //   System.out.println("enter no");
  //   int n = a.nextInt();
     int i,n;
     n=1;
     String primeno = " ";
    for(i=1;i<=100;i++)
    {
          int c = 0;
        for(n = i; n >= 1; n--)
        {
             if(i%n == 0)
            {
              c = c + 1;
             }   
        }
    if (c == 2)
    {  
       System.out.println("prime no"+i); 
    // primeno = primeno + i + " ";   
    }
    }
  //  System.out.println("Prime numbers from 1 to 100");
   /// System.out.println(primeno);
    }
}

