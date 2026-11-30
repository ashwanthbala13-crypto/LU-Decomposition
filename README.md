# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Read the inputs. Take the coefficient matrix A (and the right-hand side matrix B for solving) from the user and convert them to NumPy arrays.
2. Factorize the matrix. Decompose A using LU factorization with partial pivoting, so that A = P · L · U. lu(A) returns the matrices P, L and U, while lu_factor(A) returns the compact LU matrix and the pivot indices.
3.Solve the system. Use lu_solve((lu, pivot), B) to do forward substitution (Ly = PᵀB) followed by back substitution (UX = y), which gives the solution X.
4. Print the results. Output the lower triangular matrix L and the upper triangular matrix U for the decomposition program, and the solution matrix X for the solving program.

## Program:
(i) To find the L and U matrix
for import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U = lu (A)
print(L)
print(U)
(ii) To find the LU Decomposition of a matrix

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
# To print X matrix (solution to the equations)
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,pivot=lu_factor(A)
X=lu_solve((lu,pivot),B)
print(X)
## Output:
![lu decomposition]()
<img width="955" height="812" alt="Screenshot 2026-11-30 104822" src="https://github.com/user-attachments/assets/5e1d11e1-16cc-4a58-80f5-7fd72e23969c" />
<img width="708" height="600" alt="Screenshot 2026-11-30 104848" src="https://github.com/user-attachments/assets/0d669806-59b8-4507-b636-4a30e5d40b0f" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

