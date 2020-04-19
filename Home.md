# Welcome to the ProjectEuler wiki!

I originally hosted these solutions on my Blog but I've migrated it here because I got fed up with Wordpress. These are just extracts from the original posts without the code.

## Problem 19 - Counting Sundays
Brute force solution in R but it let me play around with the way R handles dates. Seems more straight forward than in many languages (looking at you Java).

Used a for loop initially but found that it wouldn’t iterate Date types. Could probably look into that in the future.

## Problem 12 - First triangular number with 500 divisors
OK so today I’m trying problem 12 – find the first triangular number with over 500 divisors. This is the first Project Euler problem I’ve really struggled to find a solution in a reasonable amount of time.

What’s a triangular number? It is the sequence found by summing all the natural numbers, for example the third number is 1+2+3=6. Interestingly, it counts objects arranged as a triangle.

![Melchoir / CC BY-SA (https://creativecommons.org/licenses/by-sa/3.0)](https://upload.wikimedia.org/wikipedia/commons/1/1c/First_six_triangular_numbers.svg)

This also has closed form Tn=∑ni=1i=n(n+1)2.

I started with a brute force approach – iterate through the triangular numbers and test if the number of divisors is greater than 500. I’m using the “numbers” package’s Sigma function to implement divisor function σx(n)=∑d|ndx where σ0(n) gives the total number of factors for a given number. That requires a loop, which is going to dominate for large n, so O(n2).

Not terribly efficient but it gets the correct answer. So how can we improve the algorithm? Reducing the number of times we repeat the loop would be a good place to start.

Now, a(n) and b(n+1) are co-prime – the only positive integer that divides them both is 1. This has a useful property, that lcm(a,b)=ab. Thing is, I can’t see how to incorporate it…

## Problem 11 - Largest product in a grid
I’m beginning to like R. You can capture table data from a connection (a generalised file), one of which is the clipboard, to a data frame.

4 consecutive numbers

I’m beginning to like R. You can capture table data from a connection (a generalised file), one of which is the clipboard, to a data frame.

problem.matrix <- 
    as.matrix(read.table("clipboard",sep=" "))

This gives a 20×20 matrix. Awesome. Although this all goes askew once Visual Studio is involved – I added a text file containing the data to the solution explorer and discovered it gets encoded in some fantastic way introducing a Byte Order Mark (BOM) so I needed to specify the encoding scheme.

![Moving frames of sub-matrices](https://github.com/DougieWougie/ProjectEuler/blob/master/matrix_diagonal.png)

The problem is to find the greatest product of four adjacent numbers (horizontally, vertically or diagonally) in a 20×20 grid. I’m approaching this by considering the products of multiple matrices.

Consider that the solution cannot lie, for example, in the last 3 columns because we need 4 numbers. So let’s consider a 17×17 matrix being moved along and down the data.

Remember to repeat this from right to left as there are two diagonal directions. The same approach can be taken for the rows, using a 17×20 matrix and for the columns using a 20×17 matrix.

## Problem 10 - Summation of primes
Project Euler problem 25 is to find the index of the first Fibonacci number of 1000 characters. I used the [gmp library](https://gmplib.org/manual/Fibonacci-Numbers-Algorithm.html#Fibonacci-Numbers-Algorithm) – I couldn’t find a way to get the length of a bigz data type so converted it to a string.

The gmp [fibnum](https://rdrr.io/cran/gmp/man/fibonacci.html) function is quick.

## Problem 7 - The 10001st prime number
I used a function for finding primes, it keeps coming up. It takes an integer and returns true or false by discounting even numbers except 2 and checking for divisibility up to the integer’s square root. If you consider n=sqrt{n} x sqrt{n} then if you have not found a number that divides into n evenly once reaching sqrt{n}, its factors can only be one and itself. This significantly reduces processing time and appears to be how my HP40gs works out its ISPRIME() function.