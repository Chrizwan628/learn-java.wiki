## Modifier types
Java provide the number access of modifier to set access levels for classes , variables method and constructors.
Four access levels:-

1 . visible to package the default no modifier are needed.

2. visible the class only.(private)

3. visible to the world.

4. visible to package and sub class (protected).

****Default access modifier – no key word****

Default access modifier means we do not declared modifier.
A variable declared w/o any access control modifier.


****Private access modifier****


Variable that declared private can access  within-the declared class itself.

e.x

Public class cat{

Public int a;

Public int get format()

{

Return this.a;

}

Public set format(int a)

This.a = a;

}

****Public access modifier****

A class declared public can be accessed from any other class.
e.x
public static void main(String args[])
protected access modifier.
It can be accessed only by subclass in other package . 


****Non access modifier****


Static modifier is used for creating class.
The final modifier for finalizing the implementation of classes.
The abstract modifier for creating abstract classes and methods.
Volatile modified used for threads.


##Constructor##


Every class has constructor . if we do not write constructor it is written by default. 
Public class dog{
Public dog()

{

}
Public puppy (string name)

{

//constructerer by default ..

} 
