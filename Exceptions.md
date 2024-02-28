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

        package Feb28;

        public class ExceptionDemo2 {
        public static void main(String[] args) {

        //Case 1:
        try {
            //code that may raise exception
            int data = 100 / 0;
        } catch (ArithmeticException e) {
            System.out.println(e);
        }
        //remaining code of program
        System.out.println("Remaining code...");


