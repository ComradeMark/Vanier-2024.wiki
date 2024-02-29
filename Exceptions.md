There exist checked and unchecked exceptions
* Checked exceptions:
    Checked at compile-time by compiler. These exceptions are typically related to external factors out of control of the program, such as I/O exceptions, network ops.
    ex: IOException, FileNotFoundException, ClassNotFoundException
    It is mandatory to either catch these exceptions using a try-catch block or declare that the method throws these exceptions using the 'throws' keyword.

* Unchecked exceptions:
    Unchecked exceptions are NOT checked at compile time and occur due to programming errors or unexpected conditions during runtime (ex: OutOfBoundsException).
     
**Common Java Exception scenarios:**

     int a = 50/0;//ArithmeticException

     String s = null;

     System.out.println(s.length()); //NullPointerException

_Output:_

        Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Feb28.ExceptionDemo.main(ExceptionDemo.java:5)


**Using a try - catch methodology**

       
        //Case 1:
        try {
            //code that may raise exception
            int data = 100 / 0;
        } catch (ArithmeticException e) {
            System.out.println(e);
        }
        //remaining code of program
        System.out.println("Remaining code...");

**Using a _finally_ block**
* A "finally" block is executed regardless of an exception occurring or not

            try {
            int data = 25 / 0;
            System.out.println(data);

        } catch (ArithmeticException e) {
            System.out.println(e);
        } finally {
            System.out.println("Finally block always executed");
        }
        System.out.println("Remaining code");}`



* A finally block can be used to execute closing a connection or a stream after accessing a port

**Custom exception messages using throw**
* A custom exception message may be passed by declaring the type of expected exception. 

* Catch blocks must be ordered from the most specific to the most general i.e. Catch for ArithmeticException must come before catch for Exception (see [useful charts](https://github.com/ComradeMark/Vanier-2024/wiki/Useful-charts)).

        //Nested try catch

        try {
            int result = divide(10, 0);
            System.out.println("Result " + result);
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic exception captured: " + e.getMessage()); //Passing our custom error message

        }
        System.out.println("Program continued after throw catching");

        }

        public static int divide(int dividend, int divisor) {
        if (divisor == 0) {
            throw new ArithmeticException("Cannot divide by zero dumbass!");
        } else {
            return dividend / divisor;
        }
        }


**Other custom error example**

     static void validate(int age){

        if(age<18)
            throw new ArithmeticException("Not of age");

        else System.out.println("You can vote");

     }

     public static void main(String[] args) {
        validate(13);
        validate(19);
        System.out.println("Remaining code");
     }

_Output:_

        Exception in thread "main" java.lang.ArithmeticException: Not of age

* _Throw _keyword is used to explicitly throw an exception from within a block of code or a method. 
* _Throw _keyword can only throw a single exception at a time.
* _Throw_: We are allowed to throw only one exception at a time i.e. we cannot throw multiple exceptions
* _Throws _keyword is used in the method signature to declare the exceptions that a method can potentially throw. 
* _Throws_: We can declare multiple exceptions using throws keyword that can be thrown by the method

