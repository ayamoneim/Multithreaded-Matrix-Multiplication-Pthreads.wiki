**# Overview**

***

Implement a multi-threaded matrix multiplication program.The input to the program is two matrixes A(x*y) and B(y*z) that are read from corresponding ﬁles. The output is a matrix C(x*z) that is written to an output ﬁle. A parallelized version of matrix multiplication can be done using one of these two methods: 
(1) a thread computes each row in the output C matrix, or 
(2) a thread computes each element in the output C matrix.

***

**# Requirements** 

***

• Implement the multi-threaded matrix multiplication using both methods described above. 
• Compare the two implementations according to the following: 
(1)the number of threads created and 
(2) the execution time taken. 
• Handle any errors and terminate gracefully. 
**The program should do the following: **
• The program is executed as: ./matMultp Mat1 Mat2 MatOut, where Mat1 and Mat2 are the names of the ﬁles to read the ﬁrst and second matrices, respectively. MatOut is the name of the ﬁle to write the output matrix. If the user does not enter this information, the default is a.txt and b.txt, for input matrices A and B, respectively, and c.out for the output matrix. 
• Read the number of rows and columns of the input matrices. They are written in the ﬁrst line of the ﬁle as ”row=x col=y”. 
• Read the input matrices from their corresponding ﬁles. Each row is on a separate line,columns are separated by tabs. 
• Use threads to calculate the matrix that results from multiplying the input two matrices. 
• Output the resulting matrix in a ﬁle. 
• Output the number of threads created and the time taken on the standout.

***
