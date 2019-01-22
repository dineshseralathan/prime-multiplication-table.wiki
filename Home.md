Welcome to the prime-multiplication-table wiki!

This java project has utility class that prints prime number multiplication table for a given number 'N' where N represents the number of prime numbers.

The class **PrimeMatrix.java** has 3 static methods
* _sieveOfEratosthenes()_ - pre-populate boolean array with index being the prime number and value being the given number is prime or not
* _getPrimeNumbers()_ - returns prime number array for a given number
* _printMultiplicationTable()_ - prints multiplication table for a given prime number array

> seive of Eratosthenes algorithm is leveraged to calculate the prime numbers up front (i.e cache) for  up to 100000000. This can be overriden by passing customLimit to sieveOfEratosthenes() method.

The time complexity of _sieveOfEratosthenes()_ is O(NlogN(logN)) where N is the given number up to which we find the prime numbers.

Time complexity for Prime multiplication is O(n*n). where n is the number of prime numbers. The overall time complexity is  
 O(NlogN(logN)) + O(n*n) + O(n) if other 2 methods are factored in.

Time complexity for _getPrimeNumbers()_ is O(n) where n is input for the method. Since this method already leverages the _sieveOfEratosthenes()_ actual time complexity is  O(NlogN(logN)) + O(n)

The product of prime numbers are not cached (half of the table values are repeated) since it is a constant factor compared to overall time complexity.
_sieveOfEratosthenes()_ method scales well upto 1 million although method can be used to find prime numbers beyond.

_printMultiplicationTable()_ is exposed as public method as it can be used to print any multplication table by passing array of integers.

The test class **PrimeMatrixTest.java** has junits for _printMultiplicationTable()_ and  _getPrimeNumbers()_
These junits are either run from PrimeMatrixTest.java by right clicking on the class as 'Run As' JUnit Test in an IDE (eclipse) or run as Java Application by running **PrimeMatrixTestRunner.java**.

The **PrimeMatrixTestRunner.java** can be run outside of the project as well.

To run the junits, junit.jar (I have used v4.11), org.hamcrest.core_1.3.0.v201303031735.jar and systems-rules-1.19.0.jars are needed. The executable jar has these necessary jars. Please refer README for how to get the systems-rules.jar



