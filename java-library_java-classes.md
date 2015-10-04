## Assignment 3
***Util***

Util contains framework , collection classes, event model ,  data and time.

***Java maths classes***

Class contains methods for performing basic numeric operation such as elementary exponent , logarithm square root, trigonometric function.

***e.x***

abs(double a);

exp(double a);

Ceil(double a);

floor(double a);

log(double a);

Max(float a, float b);

min(float a, float b);

pow(double a, double b);

sqrt(double a);

log10(double a);

use of maths lib. like 

e.x

System.out.print(“min”+math.min(x,y));

***Use another method to get input***.

Br in = new br (new inputStreamreader (System.in));

System.out.print(“ enter name”);

String name = In.readline();

System.out.print(“your name is”+name);

### Java calculator:
/*

 * To change this license header, choose License Headers in Project Properties.

 * To change this template file, choose Tools | Templates

 * and open the template in the editor.

 */

package Cal;

import java.util.Scanner;

public class cal {
    
    public static void main(String args[]){
    
 int a,b;

 char op;

 Scanner in = new Scanner(System.in);


 System.out.println("enter int");

 a = in.nextInt();

 System.out.println("enter int");

 b = in.nextInt();

 System.out.println("enter operator e.x +,_,*,%");

 op = in.next().charAt(0);

 if(op == '+')

     System.out.println(a+"+"+b+"="+ (a+b));

 //else12     

 if(op == '-')

     System.out.println("a - b"+"="+ (a-b));

 
    }

   
}