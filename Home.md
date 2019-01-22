Welcome to the prime-multiplication-table wiki!

This java project has utility class that prints prime number multiplication table for a given number 'N' where N represents the number of prime numbers.

The class **PrimeMatrix.java** has 3 static methods
* _sieveOfEratosthenes()_ - pre-populate boolean array with index being the prime number and value being the given number is prime or not
* _getPrimeNumbers()_ - returns prime number array for a given number
* _printMultiplicationTable()_ - prints multiplication table for a given prime number array

> seive of Eratosthenes> algorithm is leveraged to calculate the prime numbers up front (i.e cache) for  up to 100000000. This can be overriden by passing customLimit to sieveOfEratosthenes() method.

The time complexity of _sieveOfEratosthenes() is O(NlogN(logN)) where N is the given number up to which we find the prime numbers.
Time complexity for Prime multiplication is O(N*N). 
The product of prime numbers are not cached (half of the table values are repeated) since it is a constant factor compared to overall time complexity.


