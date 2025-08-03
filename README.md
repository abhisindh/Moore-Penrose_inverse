# Moore-Penrose Inverse and Applications

This repository contains the code, data, and report from my MSc Mathematics project on the **Moore-Penrose inverse** of a matrix and its applications in real-world problems, specifically **image reconstruction** and **linear regression**.

---

## 📘 Project Overview
The Moore-Penrose inverse plays a central role in solving linear systems that are not directly invertible, particularly in **least squares problems**, **image reconstruction**, and **iterative approximation methods**. This project includes:

- A well-researched MSc thesis (in PDF format)
- Python implementations for:
  - Iterative methods to compute the pseudoinverse
  - Image deblurring using pseudoinverse-based restoration
  - Linear regression using the Moore-Penrose inverse

## 📐 Mathematical Background

Given a real (or complex) matrix $ A $, the **Moore-Penrose inverse** $ A^+ $ is a unique matrix satisfying:

1. ` A A^+ A = A` 
2. ` A^+ A A^+ = A^+ `
3. ` (A A^+)^T = A A^+ `
4. ` (A^+ A)^T = A^+ A `

## 💻 Program Descriptions

### 1. `iterative_method.py`

An implementation of an **iterative binomial expansion method** to compute the Moore-Penrose inverse. The method approximates the inverse using a converging sequence, ideal for large or ill-conditioned matrices.

- Input: Real matrix `A`
- Output: Pseudoinverse `A⁺`
- Adjustable parameters: `max_iter`, `tolerance`, `binomial order`

### 2. `image_restoration.py`

Applies the Moore-Penrose inverse to **restore blurred grayscale images** by treating image blurring as a linear transformation and inverting the blurring matrix.

- Input: Blurred image, blur kernel
- Output: Restored image
- Libraries used: `numpy`, `PIL`, `matplotlib`

### 3. `linear_regression.py`

Performs **linear regression** using the pseudoinverse formula:
$$
\hat{\beta} = (X^T X)^+ X^T y
$$
This script demonstrates how the pseudoinverse offers stable solutions even when \( X^T X \) is singular or ill-conditioned.

- Input: Data matrix `X`, target vector `y`
- Output: Coefficient vector `β̂`

## 📖 Bibliography

1. A. Ben-Israel and T. N. E. Greville, *Generalized Inverses: Theory and Applications*, 2nd ed., CMS Books in Mathematics, Springer-Verlag, New York, 2003.  
2. H. Chen and Y. Wang, "A family of higher-order convergent iterative methods for computing the Moore-Penrose inverse," *Applied Mathematics and Computation*, vol. 218, no. 8, pp. 4012–4016, 2011.  
3. J. Chen and X. Zhang, *Algebraic Theory of Generalized Inverses*, Springer, 2024.  
4. S. Chountasis, V. N. Katsikis, and D. Pappas, "Applications of the Moore-Penrose inverse in digital image restoration," *Mathematical Problems in Engineering*, vol. 2009, Article ID 170724, 12 pages.  
5. T. N. E. Greville, "Note on the generalized inverse of a matrix product," *SIAM Review*, vol. 8, no. 4, pp. 518–521, 1966.  
6. D. Harrison and D. L. Rubinfeld, "Hedonic prices and the demand for clean air," *Journal of Environmental Economics and Management*, vol. 5, pp. 81–102, 1978.  
7. R. A. Horn and C. R. Johnson, *Matrix Analysis*, Cambridge University Press, Cambridge, 1985.  
8. S. Miljković, M. Miladinović, P. Stanimirović, and I. Stojanović, "Application of the pseudoinverse computation in reconstruction of blurred images," *Applied Mathematics and Computation*, vol. 355, pp. 412–425, 2019.  
9. E. H. Moore, "On the reciprocal of the general algebraic matrix," *Bulletin of the American Mathematical Society*, vol. 26, no. 9, pp. 394–395, 1920.  
10. R. Penrose, "A generalized inverse for matrices," *Mathematical Proceedings of the Cambridge Philosophical Society*, vol. 51, no. 3, pp. 406–413, 1955.  
11. X. Wang, Y. Peng, L. Lu, Z. Lu, M. Bagheri, and R. M. Summers, *NIH ChestX-ray8 Dataset*, National Institutes of Health Clinical Center, 2017. Accessed on March 27, 2025.

## 📄 License

This project is released under the [MIT License](LICENSE). Feel free to use, modify, or build upon this work with appropriate attribution.

## 🙋 Author

**Abhisindh Chatterjee**  
MSc in Mathematics, NIT Trichy  
Email: [abhisindh@hotmail.com]  
GitHub: [github.com/abhisindh]

---

> *This repository is intended for educational and research purposes. Contributions and discussions are welcome.*
