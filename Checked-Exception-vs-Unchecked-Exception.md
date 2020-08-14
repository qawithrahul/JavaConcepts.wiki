The exceptions which are checked by the compiler for smooth execution of the program are called checked exceptions. 

Example: 
HallTicketMissingException,PenNotWorkingException,FileNotFoundException etc.

In our program, if there is a chance of raising checked exceptions then compulsory we should handle the checked exception. (Either by try-catch or by throws keyword). Otherwise, we will get compile-time error.


The exceptions are not checked by the compiler whether programmer handling or not. Such type of exceptions are called unchecked exceptions.


Example: ArthmeticException, NullPointerException etc.