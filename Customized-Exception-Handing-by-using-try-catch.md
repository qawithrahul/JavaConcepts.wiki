It is highly recommended to handle exceptions. The code which may raise an exception is called risky code and we have to define that code inside try block. And corresponding handling code we have to define inside the catch block.


try{
risky code

}

catch(Exception e){

Handling code
}

Without try-catch:

```Java
class Test{

public static void main(String[] args){

System.out.println("statement1");  
System.out.println(10/0);               // Abnormal termitation
System.out.println("statement2");


}

}

With try-catch:

class Test{

public static void main(String[] args){

System.out.println("statement1");
try{  
System.out.println(10/0);   
}            // Normal termitation
catch(Exception e){
System.out.println(10/0); 
}
System.out.println("statement2");


}

}```

