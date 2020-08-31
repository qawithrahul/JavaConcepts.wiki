In our program, if there is a possibility of a rising checked exception then compulsory we should handle that checked exception. Otherwise, we will get a compile-time error saying: Unreported Exception XXX must be caught or declared to be thrown


Example1:

import java.io.*;

class Test{

public static void main(String[] args){

PrintWriter pw = new PrintWriter("abc.txt");
pw.println("hello");

}

}


Example2:

class Test{

public static void main(String[] args){

Thread.sleep(10000);
}
} // Unreported Exception: Java.lang.InterrruptedException must be caught or declared to be thrown.



We can handle this compile-time error by using the following two ways.

1) By using try-catch block

class Test{

public static void main(String[] args){
try{
Thread.sleep(10000);
}
catch(InterruptedException e){
}
}
}

2) By using throws keyword

We can throws keyword to delegate the responsibility of exception handling to the caller(It may be another method or JVM). Then the caller method is responsible to handle that exception. 

Example:

class Test{

public static void main(String[] args) throws InterruptedException{

Thread.sleep(10000);
}
}



1) throws keyword required only for checked exceptions. and usage of throws keyword for unchecked exceptions there is no use or there is no impact
2) throws keyword required only to convince the compiler. And usage of the throws keyword does not prevent abnormal termination of the program.


public class Test{

public static void main(String[] args) throws IntereptedException{

doStuff();
}

public static void doStuff() throws IntereptedException{

doMoreStuff();
}

public static void doMoreStuff() throws IntereptedException{

Thread.sleep(10000);
}

}




