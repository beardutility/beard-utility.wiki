It provides statics methods wrapping `System.out` `print` and `println` methods, creating a less-verbose way to print on stdout

eg.
```java
import static it.thommibens.beard.utility.print.Printers.*;

public class HelloWorld {

  public static void main(String[] args) {
    
    println("Hello World");

  }
}     
```

It also provides two more static methods to print interpolated strings:

eg.
```java
import static it.thommibens.beard.utility.print.Printers.*;

public class HelloWorld {

  public static void main(String[] args) {
    String delimiter = "\n"
    print("I have %d bananas %s", 8, delimiter); // prints out "I have 8 bananas \n"

    println("Tom has %d apples", 5); // prints out "Tom has 5 apples\n"

  }
}     
```