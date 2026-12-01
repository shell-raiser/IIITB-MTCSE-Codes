# ML Midterm-Style Practice Questions

Based on the pattern of AIT 511 Mid Term Examination (2026-27) Topics: PCA, GMM, SVM, Neural Networks, Clustering, KNN, Boosting, Bagging/Random Forest, Decision Trees

---

## Question Pattern Analysis from Midterm

|Q#|Marks|Pattern|Topic Area|
|---|---|---|---|
|1|4|Theory + Explanation (bias-variance, Ridge/Lasso)|Regularization|
|2|4|Mathematical Derivation (Bayes classifier → quadratic boundary)|Probabilistic Classification|
|3|4|Mathematical Derivation (MLE = Least Squares)|Linear Regression|
|4a|2|Applied Computation (Logistic regression: standardization, prediction, BCE)|Logistic Regression|
|4b|2|Applied Computation (Gradient descent step with given data)|Optimization|
|5a|1|Applied Computation (Regression tree MSE split)|Decision Trees|
|5b|3|Applied Computation (Build tree, training error, prediction)|Decision Trees|

Key Patterns:

- 2 pure theory/derivation questions (4 marks each)
    
- 2 applied computation questions split into parts (2+2, 1+3 marks)
    
- Mix of: explanation, derivation, numerical calculation, prediction
    
- Scientific calculator allowed → numerical precision expected
    

---

## Practice Questions for Your 9 Topics

---

### QUESTION 1: Theory & Explanation (4 marks)

1a. Principal Component Analysis (PCA) Explain the variance maximization and reconstruction error minimization views of PCA. Show mathematically that these two objectives are equivalent. How does the choice between covariance matrix vs. correlation matrix PCA affect the principal components when features have different physical units?

1b. Gaussian Mixture Models (GMM) Explain the difference between hard clustering (K-means) and soft clustering (GMM). Why is GMM said to be a "probabilistic" version of K-means? Describe how the Expectation-Maximization (EM) algorithm iteratively improves the Gaussian parameters, and what the "responsibilities" γᵢₖ represent geometrically.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 1a. PCA: Variance Maximization ≡ Reconstruction Error Minimization

Variance Maximization View:

- Project centered data $\tilde{\mathbf{X}}$ onto unit vector $\mathbf{v}$: scores = $\tilde{\mathbf{X}}\mathbf{v}$
    
- Variance of projections: $\frac{1}{n-1}\mathbf{v}^T\tilde{\mathbf{X}}^T\tilde{\mathbf{X}}\mathbf{v} = \mathbf{v}^T\mathbf{C}\mathbf{v}$
    
- Maximize $\mathbf{v}^T\mathbf{C}\mathbf{v}$ subject to $\|\mathbf{v}\|=1$
    
- Lagrangian: $\mathcal{L} = -\mathbf{v}^T\mathbf{C}\mathbf{v} + \lambda(\mathbf{v}^T\mathbf{v} - 1)$
    
- Solution: $\mathbf{C}\mathbf{v} = \lambda\mathbf{v}$ → eigenvector of covariance matrix
    
- Maximum variance = largest eigenvalue 1
    

Reconstruction Error Minimization View:

- Reconstruction from PC scores: $\hat{\mathbf{x}}_i = \mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i$
    
- MSE = $\frac{1}{n}\sum\|\tilde{\mathbf{x}}_i - \mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i\|^2$
    
- Expand: $\|\tilde{\mathbf{x}}_i\|^2 - 2\tilde{\mathbf{x}}_i^T\mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i + \tilde{\mathbf{x}}_i^T\mathbf{V}_k\mathbf{V}_k^T\mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i$
    
- Since $\mathbf{V}_k^T\mathbf{V}_k = \mathbf{I}_k$: MSE = $\|\tilde{\mathbf{x}}_i\|^2 - \tilde{\mathbf{x}}_i^T\mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i$
    
- Sum over i: Total MSE = $\sum\|\tilde{\mathbf{x}}_i\|^2 - \sum\tilde{\mathbf{x}}_i^T\mathbf{V}_k\mathbf{V}_k^T\tilde{\mathbf{x}}_i$
    
- First term = constant (total variance). Second term = variance captured by PCs.
    
- Minimizing MSE ⇔ Maximizing captured variance = j=1kj
    

Covariance vs Correlation Matrix:

- Covariance PCA: Uses $\mathbf{C} = \frac{1}{n-1}\tilde{\mathbf{X}}^T\tilde{\mathbf{X}}$. Features with larger variance dominate PCs. Use when all features have same units (e.g., pixel intensities).
    
- Correlation PCA: Standardize each feature to unit variance first: xij=xij-xjsj. Equivalent to PCA on correlation matrix $\mathbf{R}$. Use when features have different units/scales (e.g., height in cm, weight in kg, age in years).
    

---

### 1b. GMM: Soft Clustering & EM Algorithm

Hard vs Soft Clustering:

|Aspect|K-means (Hard)|GMM (Soft)|
|---|---|---|
|Assignment|Each point → exactly one cluster|Each point → probability distribution over clusters|
|Output|Discrete cluster labels|Responsibilities $\gamma_{ik} = p(z=k|
|Cluster shape|Spherical (equal variance)|Elliptical (full covariance $\boldsymbol{\Sigma}_k$)|
|Objective|Minimize WCSS|Maximize log-likelihood|

Why "Probabilistic" K-means?

- GMM assumes data generated from mixture of Gaussians: $p(\mathbf{x}) = \sum_{k=1}^K w_k \mathcal{N}(\mathbf{x}|\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$
    
- E-step computes $p(z=k|\mathbf{x}_i)$ — "responsibility" of component k for point i
    
- M-step updates parameters via weighted MLE using responsibilities as weights
    
- As $\boldsymbol{\Sigma}_k \to \sigma^2\mathbf{I}$ and responsibilities → hard 0/1, GMM → K-means
    

EM Algorithm:

1. Initialize: $\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k, w_k$ (e.g., K-means++ for means)
    
2. E-step: Compute responsibilities $$\gamma_{ik} = \frac{w_k \mathcal{N}(\mathbf{x}_i|\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)}{\sum_{j=1}^K w_j \mathcal{N}(\mathbf{x}_i|\boldsymbol{\mu}_j, \boldsymbol{\Sigma}_j)}$$
    
3. M-step: Update parameters via weighted MLE $$\boldsymbol{\mu}_k = \frac{\sum_i \gamma_{ik} \mathbf{x}_i}{\sum_i \gamma_{ik}}, \quad \boldsymbol{\Sigma}_k = \frac{\sum_i \gamma_{ik} (\mathbf{x}_i-\boldsymbol{\mu}_k)(\mathbf{x}_i-\boldsymbol{\mu}_k)^T}{\sum_i \gamma_{ik}}, \quad w_k = \frac{1}{n}\sum_i \gamma_{ik}$$
    
4. Repeat until convergence (log-likelihood change < threshold)
    

Geometric Meaning of ik:

- Soft assignment: ik[0,1], kik=1
    
- High ik → point $\mathbf{x}_i$ "belongs" mostly to cluster k
    
- Elliptical contours of constant probability around each $\boldsymbol{\mu}_k$
    

</details>

  

---

### QUESTION 2: Mathematical Derivation (4 marks)

2a. Support Vector Machines (SVM) Starting from the primal optimization problem for hard-margin SVM: $$\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|^2 \quad \text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1, \quad \forall i$$

Derive the Lagrange dual problem. Show that the optimal weight vector can be expressed as $\mathbf{w}^* = \sum_{i=1}^n \alpha_i y_i \mathbf{x}_i$ where only support vectors (αᵢ > 0) contribute. State the KKT conditions and explain their geometric significance.

2b. Neural Networks (Backpropagation) For a 2-layer neural network with sigmoid activations:

- Layer 1: $\mathbf{z}^1 = \mathbf{W}^1 \mathbf{x} + \mathbf{b}^1$, $\mathbf{a}^1 = \sigma(\mathbf{z}^1)$
    
- Layer 2: $z^2 = \mathbf{w}^2 \cdot \mathbf{a}^1 + b^2$, y=(z2)
    
- Binary Cross-Entropy Loss: L=-[yy+(1-y)(1-y)]
    

Derive the gradient $\frac{\partial L}{\partial \mathbf{W}^1}$ using the chain rule. Show that the error term for the hidden layer is $\boldsymbol{\delta}^1 = (\mathbf{w}^2)^T \delta^2 \odot \sigma'(\mathbf{z}^1)$ where 2=y-y. Explain why this is called "backpropagation."

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 2a. SVM Dual Derivation

Primal Problem: $$\min_{\mathbf{w}, b} \frac{1}{2}\|\mathbf{w}\|^2 \quad \text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) - 1 \ge 0, \quad \forall i$$

Lagrangian: $$\mathcal{L}_p(\mathbf{w}, b, \boldsymbol{\alpha}) = \frac{1}{2}\|\mathbf{w}\|^2 - \sum_{i=1}^n \alpha_i [y_i(\mathbf{w}^T\mathbf{x}_i + b) - 1]$$ with i0 (dual variables / Lagrange multipliers).

Stationarity Conditions (set derivatives to 0): $$\frac{\partial \mathcal{L}_p}{\partial \mathbf{w}} = \mathbf{w} - \sum_{i=1}^n \alpha_i y_i \mathbf{x}_i = 0 \quad \Rightarrow \quad \mathbf{w} = \sum_{i=1}^n \alpha_i y_i \mathbf{x}_i$$ $$\frac{\partial \mathcal{L}_p}{\partial b} = -\sum_{i=1}^n \alpha_i y_i = 0 \quad \Rightarrow \quad \sum_{i=1}^n \alpha_i y_i = 0$$

Substitute back into Lagrangian: $$\mathcal{L}_p = \frac{1}{2}\left(\sum_i \alpha_i y_i \mathbf{x}_i\right)^T\left(\sum_j \alpha_j y_j \mathbf{x}_j\right) - \sum_i \alpha_i y_i \left(\sum_j \alpha_j y_j \mathbf{x}_j\right)^T\mathbf{x}_i - b\sum_i \alpha_i y_i + \sum_i \alpha_i$$ $$= \frac{1}{2}\sum_{i,j} \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T\mathbf{x}_j - \sum_{i,j} \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T\mathbf{x}_j + 0 + \sum_i \alpha_i$$ $$= \sum_i \alpha_i - \frac{1}{2}\sum_{i,j} \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T\mathbf{x}_j$$

Dual Problem: $$\max_{\boldsymbol{\alpha}} \mathcal{L}_D = \sum_{i=1}^n \alpha_i - \frac{1}{2}\sum_{i=1}^n\sum_{j=1}^n \alpha_i \alpha_j y_i y_j \mathbf{x}_i^T\mathbf{x}_j$$ $$\text{s.t.} \quad \sum_{i=1}^n \alpha_i y_i = 0, \quad \alpha_i \ge 0 \quad \forall i$$

Optimal Weight Vector: $$\mathbf{w}^* = \sum_{i: \alpha_i > 0} \alpha_i y_i \mathbf{x}_i$$

Only points with i>0 (support vectors) contribute!

KKT Conditions:

1. Primal feasibility: $y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1$
    
2. Dual feasibility: i0
    
3. Complementary slackness: $\alpha_i [y_i(\mathbf{w}^T\mathbf{x}_i + b) - 1] = 0$
    
4. Stationarity: $\mathbf{w} = \sum \alpha_i y_i \mathbf{x}_i$, iyi=0
    

Geometric Significance:

- $\alpha_i > 0 \iff y_i(\mathbf{w}^T\mathbf{x}_i + b) = 1$ → point lies on the margin boundary (support vector)
    
- $\alpha_i = 0 \iff y_i(\mathbf{w}^T\mathbf{x}_i + b) > 1$ → point correctly classified outside margin, doesn't affect decision boundary
    
- The margin is exactly determined by the support vectors
    

---

### 2b. Backpropagation Derivation

Forward Pass: $$\mathbf{z}^1 = \mathbf{W}^1 \mathbf{x} + \mathbf{b}^1, \quad \mathbf{a}^1 = \sigma(\mathbf{z}^1)$$ $$z^2 = (\mathbf{w}^2)^T \mathbf{a}^1 + b^2, \quad \hat{y} = \sigma(z^2)$$

Loss (BCE): L=-[yy+(1-y)(1-y)]

Chain Rule for $\frac{\partial L}{\partial \mathbf{W}^1}$: $$\frac{\partial L}{\partial \mathbf{W}^1} = \frac{\partial L}{\partial \hat{y}} \cdot \frac{\partial \hat{y}}{\partial z^2} \cdot \frac{\partial z^2}{\partial \mathbf{a}^1} \cdot \frac{\partial \mathbf{a}^1}{\partial \mathbf{z}^1} \cdot \frac{\partial \mathbf{z}^1}{\partial \mathbf{W}^1}$$

Step-by-step:

1. Ly=-yy+1-y1-y
    
2. yz2=y(1-y) (sigmoid derivative)
    
3. $\frac{\partial z^2}{\partial \mathbf{a}^1} = (\mathbf{w}^2)^T$
    
4. $\frac{\partial \mathbf{a}^1}{\partial \mathbf{z}^1} = \text{diag}(\sigma'(\mathbf{z}^1)) = \text{diag}(\mathbf{a}^1 \odot (1-\mathbf{a}^1))$
    
5. $\frac{\partial \mathbf{z}^1}{\partial \mathbf{W}^1} = \mathbf{x}^T$
    

Define Output Error: 2=Lz2=Lyyz2=-yy+1-y1-yy(1-y)=y-y

Hidden Layer Error: $$\boldsymbol{\delta}^1 = \frac{\partial L}{\partial \mathbf{z}^1} = \frac{\partial L}{\partial z^2} \cdot \frac{\partial z^2}{\partial \mathbf{a}^1} \cdot \frac{\partial \mathbf{a}^1}{\partial \mathbf{z}^1} = \delta^2 \cdot (\mathbf{w}^2)^T \odot \sigma'(\mathbf{z}^1) = (\mathbf{w}^2)^T \delta^2 \odot \mathbf{a}^1 \odot (1-\mathbf{a}^1)$$

Gradient for $\mathbf{W}^1$: $$\frac{\partial L}{\partial \mathbf{W}^1} = \boldsymbol{\delta}^1 \mathbf{x}^T$$

Why "Backpropagation"?

- Error 2 computed at output → propagated backward to hidden layer
    
- Hidden error $\boldsymbol{\delta}^1 = (\mathbf{w}^2)^T \delta^2 \odot \sigma'(\mathbf{z}^1)$ depends on next layer's weights and error
    
- Gradients flow backward through the network: output → hidden → input
    
- Efficient: reuses computations, avoids redundant chain rule expansions
    
- Complexity: O(L) layers instead of exponential in paths
    

</details>

  

---

### QUESTION 3: Mathematical Derivation (4 marks)

3a. K-Means Clustering Given data points $\{\mathbf{x}_1, \dots, \mathbf{x}_n\} \subset \mathbb{R}^d$ and k clusters with centroids $\{\boldsymbol{\mu}_1, \dots, \boldsymbol{\mu}_k\}$, the K-means objective is: $$J = \sum_{j=1}^k \sum_{\mathbf{x}_i \in C_j} \|\mathbf{x}_i - \boldsymbol{\mu}_j\|^2$$

Show that the assignment step (minimizing J w.r.t cluster assignments with fixed centroids) assigns each point to its nearest centroid, and the update step (minimizing J w.r.t centroids with fixed assignments) sets $\boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i$. Prove that each iteration does not increase the objective J.

3b. AdaBoost (Boosting) For AdaBoost with weak classifiers $f_t: \mathcal{X} \to \{\pm 1\}$ and voting weights t=121-tt, where t is the weighted error, show that the weight update: $$D_{t+1}(i) = \frac{D_t(i) \exp(-\alpha_t y_i f_t(\mathbf{x}_i))}{Z_t}$$

increases the weight of misclassified examples and decreases the weight of correctly classified ones. Derive the training error bound: $\text{err}_{\text{train}} \le \prod_{t=1}^T 2\sqrt{\epsilon_t(1-\epsilon_t)}$.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 3a. K-Means Derivation

Objective: $$J = \sum_{j=1}^k \sum_{\mathbf{x}_i \in C_j} \|\mathbf{x}_i - \boldsymbol{\mu}_j\|^2$$

Assignment Step (fixed centroids): For each point $\mathbf{x}_i$, choose cluster j that minimizes $\|\mathbf{x}_i - \boldsymbol{\mu}_j\|^2$. $$\Rightarrow C_j = \{\mathbf{x}_i : j = \arg\min_l \|\mathbf{x}_i - \boldsymbol{\mu}_l\|^2\}$$ This minimizes J because each term is independent given centroids.

Update Step (fixed assignments): Minimize J w.r.t $\boldsymbol{\mu}_j$: $$\frac{\partial J}{\partial \boldsymbol{\mu}_j} = \sum_{\mathbf{x}_i \in C_j} 2(\boldsymbol{\mu}_j - \mathbf{x}_i) = 0$$ $$\Rightarrow |C_j|\boldsymbol{\mu}_j = \sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i \quad \Rightarrow \quad \boldsymbol{\mu}_j = \frac{1}{|C_j|}\sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i$$ This is the mean of points in cluster j, minimizing sum of squared distances.

Monotonic Decrease of J:

- Assignment step: minimizes J over assignments with centroids fixed → J(t+1/2)J(t)
    
- Update step: minimizes J over centroids with assignments fixed → J(t+1)J(t+1/2)
    
- Therefore J(t+1)J(t) — each iteration does not increase J
    

Since there are finitely many partitions, algorithm converges to local minimum.

---

### 3b. AdaBoost Weight Update & Error Bound

Weight Update Analysis: $$D_{t+1}(i) = \frac{D_t(i) \exp(-\alpha_t y_i f_t(\mathbf{x}_i))}{Z_t}$$

- Correctly classified: $y_i f_t(\mathbf{x}_i) = +1$ $$D_{t+1}(i) \propto D_t(i) \exp(-\alpha_t) = D_t(i) \cdot \underbrace{\exp\left(-\frac{1}{2}\ln\frac{1-\epsilon_t}{\epsilon_t}\right)}_{< 1} = D_t(i) \sqrt{\frac{\epsilon_t}{1-\epsilon_t}} < D_t(i)$$ Weight decreases.
    
- Misclassified: $y_i f_t(\mathbf{x}_i) = -1$ Dt+1(i)Dt(i)(t)=Dt(i)1-tt>Dt(i)
    

 Weight increases.

Since t<0.5 (weak learner better than random), 1-tt>1.

Training Error Bound:

The final classifier: $F_T(\mathbf{x}) = \text{sign}\left(\sum_{t=1}^T \alpha_t f_t(\mathbf{x})\right)$.

Training error on unweighted sample: $$\text{err}_{\text{train}} = \frac{1}{n}\sum_{i=1}^n \mathbb{1}(F_T(\mathbf{x}_i) \ne y_i) \le \frac{1}{n}\sum_{i=1}^n \exp\left(-y_i \sum_{t=1}^T \alpha_t f_t(\mathbf{x}_i)\right)$$ (using $\mathbb{1}(z \le 0) \le e^{-z}$)

$$= \frac{1}{n}\sum_{i=1}^n \prod_{t=1}^T \exp(-\alpha_t y_i f_t(\mathbf{x}_i))$$

From weight update: $D_{t+1}(i) = \frac{D_t(i) \exp(-\alpha_t y_i f_t(\mathbf{x}_i))}{Z_t}$ $$\Rightarrow \exp(-\alpha_t y_i f_t(\mathbf{x}_i)) = \frac{D_{t+1}(i)}{D_t(i)} Z_t$$

Telescoping product: $$\prod_{t=1}^T \exp(-\alpha_t y_i f_t(\mathbf{x}_i)) = \frac{D_{T+1}(i)}{D_1(i)} \prod_{t=1}^T Z_t = n D_{T+1}(i) \prod_{t=1}^T Z_t$$

Sum over i: $$\text{err}_{\text{train}} \le \sum_i D_{T+1}(i) \prod_t Z_t = 1 \cdot \prod_{t=1}^T Z_t$$

Now compute Zt: $$Z_t = \sum_i D_t(i) \exp(-\alpha_t y_i f_t(\mathbf{x}_i)) = \sum_{\text{correct}} D_t(i) e^{-\alpha_t} + \sum_{\text{wrong}} D_t(i) e^{\alpha_t}$$ =(1-t)e-t+tet

Substitute t=121-tt: $$e^{\alpha_t} = \sqrt{\frac{1-\epsilon_t}{\epsilon_t}}, \quad e^{-\alpha_t} = \sqrt{\frac{\epsilon_t}{1-\epsilon_t}}$$ Zt=(1-t)t1-t+t1-tt=2t(1-t)

Therefore: $$\text{err}_{\text{train}} \le \prod_{t=1}^T 2\sqrt{\epsilon_t(1-\epsilon_t)} = \prod_{t=1}^T \sqrt{1 - 4\gamma_t^2}$$ where t=12-t is the "edge" over random guessing.

Since 1-42e-22, we get exponential decay: $\text{err}_{\text{train}} \le \exp\left(-2\sum_t \gamma_t^2\right)$.

</details>

  

---

### QUESTION 4: Applied Computation — Part A (2 marks) + Part B (2 marks)

4a. PCA — Numerical Computation Consider a centered dataset with 3 features and covariance matrix: $$\mathbf{C} = \begin{bmatrix} 4 & 2 & 0 \\ 2 & 3 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

The eigenvalues are 1=5,2=2,3=1 with corresponding eigenvectors: $$\mathbf{v}_1 = \frac{1}{\sqrt{5}}\begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix}, \quad \mathbf{v}_2 = \frac{1}{\sqrt{5}}\begin{bmatrix} -1 \\ 2 \\ 0 \end{bmatrix}, \quad \mathbf{v}_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}$$

(i) What fraction of total variance is captured by the first principal component? (ii) If a new data point $\mathbf{x}_{\text{new}} = [2, 4, 3]^T$ is projected onto the first PC, what is its score (coordinate)? (iii) If we keep only the first 2 PCs, what is the reconstruction MSE for this point?

4b. GMM — E-Step Computation A 1D GMM with 2 components has current parameters:

- Component 1: 1=0,1=1,w1=0.6
    
- Component 2: 2=5,2=2,w2=0.4
    

For data point x=1.5, compute the responsibilities 1=p(z=1|x) and 2=p(z=2|x). Show your work.

Recall: $\mathcal{N}(x|\mu,\sigma) = \frac{1}{\sqrt{2\pi}\sigma}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 4a. PCA Numerical Computation

(i) Fraction of variance by PC1: Total variance = $\text{Tr}(\mathbf{C}) = \lambda_1 + \lambda_2 + \lambda_3 = 5 + 2 + 1 = 8$ $$\text{FVE}_1 = \frac{\lambda_1}{\sum \lambda_j} = \frac{5}{8} = 0.625 = 62.5\%$$

(ii) Score on PC1: Projection: $z_1 = \mathbf{v}_1^T \mathbf{x}_{\text{new}} = \frac{1}{\sqrt{5}}[2, 1, 0] \cdot [2, 4, 3]^T = \frac{1}{\sqrt{5}}(4 + 4 + 0) = \frac{8}{\sqrt{5}} \approx \frac{8}{2.236} \approx 3.58$

(iii) Reconstruction MSE with 2 PCs: Reconstruction error variance = variance in discarded directions = 3=1 $$\text{MSE} = \frac{1}{n}\sum \|\tilde{\mathbf{x}}_i - \mathbf{V}_2\mathbf{V}_2^T\tilde{\mathbf{x}}_i\|^2 = \lambda_3 = 1$$ (For a single point, the expected squared reconstruction error equals the sum of discarded eigenvalues)

---

### 4b. GMM E-Step Computation

Gaussian PDFs: $$\mathcal{N}(x|\mu_1=0, \sigma_1=1) = \frac{1}{\sqrt{2\pi}} e^{-1.5^2/2} = \frac{1}{\sqrt{2\pi}} e^{-1.125} \approx 0.3989 \times 0.3247 \approx 0.1295$$ $$\mathcal{N}(x|\mu_2=5, \sigma_2=2) = \frac{1}{2\sqrt{2\pi}} e^{-(1.5-5)^2/8} = \frac{1}{2\sqrt{2\pi}} e^{-12.25/8} = \frac{1}{2\sqrt{2\pi}} e^{-1.53125} \approx 0.1995 \times 0.2163 \approx 0.0431$$

Numerator (unnormalized responsibilities): $$\text{num}_1 = w_1 \mathcal{N}(x|\mu_1,\sigma_1) = 0.6 \times 0.1295 = 0.0777$$ $$\text{num}_2 = w_2 \mathcal{N}(x|\mu_2,\sigma_2) = 0.4 \times 0.0431 = 0.01724$$

Normalization: $$\text{sum} = 0.0777 + 0.01724 = 0.09494$$

Responsibilities: 1=0.07770.094940.818

 2=0.017240.094940.182

Check: 1+21 ✓

Interpretation: Point x=1.5 is much closer to component 1 (=0) than component 2 (=5), so responsibility for component 1 is high (~82%).

</details>

  

---

### QUESTION 5: Applied Computation — Part A (1 mark) + Part B (3 marks)

5a. SVM — Support Vector Identification For a trained linear SVM with $\mathbf{w} = [2, -1]^T, b = 0.5$, and the following support vectors:

|Index|$\mathbf{x}_i$|yi|i|
|---|---|---|---|
|1|[1, 1]|+1|0.3|
|2|[2, 0]|+1|0.2|
|3|[-1, -1]|-1|0.5|

Verify that the KKT condition iyi=0 holds. What is the decision function value for a test point $\mathbf{x}_{\text{test}} = [0, 0]^T$? What is the predicted class?

5b. Neural Networks — One Gradient Descent Step A 1-hidden-layer neural network for binary classification:

- Input: $\mathbf{x} = [1, 0.5]^T$ (2 features)
    
- Hidden layer (2 neurons, sigmoid): $\mathbf{W}^1 = \begin{bmatrix} 0.5 & -0.3 \\ 0.2 & 0.4 \end{bmatrix}$, $\mathbf{b}^1 = [0.1, -0.2]^T$
    
- Output layer (1 neuron, sigmoid): $\mathbf{w}^2 = [0.6, -0.4]^T$, b2=0.05
    
- Target: y=1
    
- Learning rate: =0.1
    
- Loss: Binary Cross-Entropy
    

(i) Forward pass: Compute y (show intermediate values $\mathbf{z}^1, \mathbf{a}^1, z^2$). (ii) Backward pass: Compute 2, $\boldsymbol{\delta}^1$, then $\frac{\partial L}{\partial \mathbf{W}^1}$, $\frac{\partial L}{\partial \mathbf{w}^2}$. (iii) Update: Compute new $\mathbf{W}^1$ and $\mathbf{w}^2$ after one GD step. (iv) Does the loss decrease? Explain.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 5a. SVM Support Vector Verification

KKT Condition iyi=0: i=13iyi=0.3(+1)+0.2(+1)+0.5(-1)=0.3+0.2-0.5=0

 ✓ Condition holds.

Decision Function: $$f(\mathbf{x}) = \mathbf{w}^T\mathbf{x} + b = 2x_1 - x_2 + 0.5$$

For $\mathbf{x}_{\text{test}} = [0, 0]^T$: f([0,0])=2(0)-0+0.5=0.5

Predicted Class: $$\hat{y} = \text{sign}(f(\mathbf{x})) = \text{sign}(0.5) = +1$$

Note: The support vectors define $\mathbf{w}$ and b: $$\mathbf{w} = \sum \alpha_i y_i \mathbf{x}_i = 0.3(+1)[1,1] + 0.2(+1)[2,0] + 0.5(-1)[-1,-1] = [0.3+0.4+0.5, 0.3+0+0.5] = [1.2, 0.8]$$ Wait, this gives [1.2,0.8], not [2,-1]. The given $\mathbf{w}$ and support vectors are inconsistent! In a real exam, use the given $\mathbf{w}, b$ for prediction.

---

### 5b. Neural Network Gradient Descent Step

Forward Pass:

Layer 1: $$\mathbf{z}^1 = \mathbf{W}^1 \mathbf{x} + \mathbf{b}^1 = \begin{bmatrix} 0.5 & -0.3 \\ 0.2 & 0.4 \end{bmatrix} \begin{bmatrix} 1 \\ 0.5 \end{bmatrix} + \begin{bmatrix} 0.1 \\ -0.2 \end{bmatrix} = \begin{bmatrix} 0.5 - 0.15 + 0.1 \\ 0.2 + 0.2 - 0.2 \end{bmatrix} = \begin{bmatrix} 0.45 \\ 0.2 \end{bmatrix}$$

$$\mathbf{a}^1 = \sigma(\mathbf{z}^1) = \begin{bmatrix} \sigma(0.45) \\ \sigma(0.2) \end{bmatrix} = \begin{bmatrix} \frac{1}{1+e^{-0.45}} \\ \frac{1}{1+e^{-0.2}} \end{bmatrix} \approx \begin{bmatrix} 0.610 \\ 0.550 \end{bmatrix}$$

Layer 2: $$z^2 = (\mathbf{w}^2)^T \mathbf{a}^1 + b^2 = [0.6, -0.4] \cdot [0.610, 0.550]^T + 0.05 = 0.366 - 0.220 + 0.05 = 0.196$$ y=(z2)=11+e-0.1960.549

Loss: L=-[yy+(1-y)(1-y)]=-[10.549+0]-(-0.599)=0.599

Backward Pass:

Output error: 2=y-y=0.549-1=-0.451

Hidden layer error: $$\boldsymbol{\delta}^1 = (\mathbf{w}^2)^T \delta^2 \odot \sigma'(\mathbf{z}^1) = \begin{bmatrix} 0.6 \\ -0.4 \end{bmatrix} (-0.451) \odot \mathbf{a}^1 \odot (1-\mathbf{a}^1)$$ $$\mathbf{a}^1 \odot (1-\mathbf{a}^1) = [0.610 \times 0.390, \quad 0.550 \times 0.450] = [0.238, 0.248]$$ $$\boldsymbol{\delta}^1 = [-0.2706, \quad 0.1804] \odot [0.238, \quad 0.248] = [-0.0644, \quad 0.0447]$$

Gradients:

$$\frac{\partial L}{\partial \mathbf{w}^2} = \delta^2 \cdot \mathbf{a}^1 = -0.451 \times [0.610, 0.550] = [-0.275, \quad -0.248]$$ Lb2=2=-0.451

$$\frac{\partial L}{\partial \mathbf{W}^1} = \boldsymbol{\delta}^1 \mathbf{x}^T = \begin{bmatrix} -0.0644 \\ 0.0447 \end{bmatrix} \begin{bmatrix} 1 & 0.5 \end{bmatrix} = \begin{bmatrix} -0.0644 & -0.0322 \\ 0.0447 & 0.0224 \end{bmatrix}$$ $$\frac{\partial L}{\partial \mathbf{b}^1} = \boldsymbol{\delta}^1 = \begin{bmatrix} -0.0644 \\ 0.0447 \end{bmatrix}$$

Parameter Update (=0.1):

$$\mathbf{W}^1_{\text{new}} = \mathbf{W}^1 - 0.1 \times \frac{\partial L}{\partial \mathbf{W}^1} = \begin{bmatrix} 0.5 & -0.3 \\ 0.2 & 0.4 \end{bmatrix} - \begin{bmatrix} -0.00644 & -0.00322 \\ 0.00447 & 0.00224 \end{bmatrix} = \begin{bmatrix} 0.5064 & -0.2968 \\ 0.1955 & 0.3978 \end{bmatrix}$$

$$\mathbf{w}^2_{\text{new}} = \mathbf{w}^2 - 0.1 \times \frac{\partial L}{\partial \mathbf{w}^2} = [0.6, -0.4] - 0.1[-0.275, -0.248] = [0.6275, -0.3752]$$

$$b^2_{\text{new}} = 0.05 - 0.1(-0.451) = 0.0951$$ $$\mathbf{b}^1_{\text{new}} = [0.1, -0.2] - 0.1[-0.0644, 0.0447] = [0.1064, -0.2045]$$

Does Loss Decrease? Yes, gradient descent moves parameters in direction of negative gradient. For small enough , the loss should decrease. We can verify by recomputing forward pass with new parameters (would show y closer to 1, so BCE loss smaller).

</details>

  

---

### QUESTION 6: Applied Computation — Clustering (4 marks)

6a. K-Means — Two Iterations (2 marks) Given 1D data points: {1,2,3,8,9,10} and k=2 with initial centroids 1(0)=1.5, 2(0)=9.5.

Perform two full iterations of K-means (assignment → update → assignment → update). Show cluster assignments and centroid values at each step. What is the final WCSS?

6b. DBSCAN — Cluster Assignment (2 marks) Consider 2D points with =1.5, $\text{minPts} = 3$:

- A: (1, 1), B: (1.2, 1.1), C: (1.5, 1), D: (2, 2), E: (2.1, 2.2), F: (8, 8), G: (8.1, 8.2)
    

(i) Identify core points, border points, and noise points. (ii) What clusters are formed? (iii) How does DBSCAN handle the outlier F compared to K-means?

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 6a. K-Means Two Iterations

Initial: 1(0)=1.5, 2(0)=9.5

Iteration 1 — Assignment:

|Point|Dist to 1|Dist to 2|Cluster|
|---|---|---|---|
|1|0.5|8.5|1|
|2|0.5|7.5|1|
|3|1.5|6.5|1|
|8|6.5|1.5|2|
|9|7.5|0.5|2|
|10|8.5|0.5|2|

C1={1,2,3}, C2={8,9,10}

Iteration 1 — Update: $$\mu_1^{(1)} = \frac{1+2+3}{3} = 2, \quad \mu_2^{(1)} = \frac{8+9+10}{3} = 9$$

Iteration 2 — Assignment (same centroids):

|Point|Dist to 1=2|Dist to 2=9|Cluster|
|---|---|---|---|
|1|1|8|1|
|2|0|7|1|
|3|1|6|1|
|8|6|1|2|
|9|7|0|2|
|10|8|1|2|

Assignments unchanged → converged.

Final WCSS: $$WCSS = \sum_{\mathbf{x} \in C_1} (x - 2)^2 + \sum_{\mathbf{x} \in C_2} (x - 9)^2 = (1+0+1) + (1+0+1) = 4$$

---

### 6b. DBSCAN Cluster Assignment

Parameters: =1.5, $\text{minPts} = 3$

Pairwise distances within :

- Cluster 1 region (A,B,C,D,E): all pairwise distances within ~1.5
    
- A(1,1): neighbors B(0.22), C(0.5), D(1.41) → 3 neighbors + self = 4 ≥ 3 → core
    
- B(1.2,1.1): neighbors A(0.22), C(0.32), D(1.0) → 4 ≥ 3 → core
    
- C(1.5,1): neighbors A(0.5), B(0.32), D(1.12) → 4 ≥ 3 → core
    
- D(2,2): neighbors A(1.41), B(1.0), C(1.12), E(0.22) → 5 ≥ 3 → core
    
- E(2.1,2.2): neighbors D(0.22) → only 2 (D, self) < 3 → border (reachable from core D)
    
- F(8,8): neighbors G(0.14) → 2 < 3 → noise
    
- G(8.1,8.2): neighbors F(0.14) → 2 < 3 → noise
    

Points Classification:

- Core: A, B, C, D (4 points)
    
- Border: E (density-reachable from D)
    
- Noise: F, G
    

Clusters Formed:

- Cluster 1: {A, B, C, D, E} (all density-connected)
    
- F and G are noise (not enough points to form cluster)
    

DBSCAN vs K-means for Outlier F:

- DBSCAN: Identifies F as noise (low density), doesn't force it into a cluster. F and G form a small group (< minPts) → noise.
    
- K-means: Would assign F to some cluster (e.g., if k=2, one cluster for A-E, one for F-G). Forces every point into a cluster, distorting centroids. Sensitive to outliers.
    

</details>

  

---

### QUESTION 7: Applied Computation — Ensemble Methods (4 marks)

7a. Random Forest — Feature Subset (2 marks) A Random Forest with D=6 features uses $d = \lfloor \sqrt{D} \rfloor$ features per split. At a node with 100 samples, feature X3 gives MSE reduction of 12.4, while X5 gives 8.7. But X3 is not in the random subset of features for this split, while X5 is.

(i) Which feature will be chosen for the split? (ii) If we repeated this node split across many trees, what fraction of trees would consider X3? (iii) How does this feature sampling reduce correlation between trees compared to bagging?

7b. AdaBoost — Weight Update Example (2 marks) Consider 5 training examples with initial weights D1=[0.2,0.2,0.2,0.2,0.2]. Weak classifier f1 predictions and true labels:

|i|1|2|3|4|5|
|---|---|---|---|---|---|
|yi|+1|+1|-1|-1|+1|
|$f_1(\mathbf{x}_i)$|+1|+1|+1|-1|+1|

(i) Compute 1, 1, and the normalization constant Z1. (ii) Compute the updated weights D2(i) for all 5 examples. (iii) Which example(s) get the highest weight? Why?

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 7a. Random Forest Feature Subset

(i) Feature chosen: Only features in the random subset are considered. Since X3 subset, X5 is chosen (best among available candidates).

(ii) Fraction of trees considering X3: D=6, $d = \lfloor \sqrt{6} \rfloor = 2$ features per split. Probability X3 is in subset: $\frac{\binom{5}{1}}{\binom{6}{2}} = \frac{5}{15} = \frac{1}{3} \approx 33.3\%$

(iii) Feature Sampling Decorrelation:

- Bagging: All D features available at every split. If X3 is very predictive, every tree uses X3 at top splits → trees highly correlated.
    
- Random Forest: Only d<D features per split. Even if X3 is strong, only ~33% of trees consider it at a given split. Other trees must use different features (X1,X2,X4,X5,X6).
    
- Result: Trees are decorrelated → averaging reduces variance more effectively.
    
- Also speeds up training: fewer features to evaluate per split.
    

---

### 7b. AdaBoost Weight Update

Given: D1=[0.2,0.2,0.2,0.2,0.2] Predictions: f1=[+1,+1,+1,-1,+1] Labels: y=[+1,+1,-1,-1,+1]

(i) Error 1, weight 1, normalization Z1:

Correct: i=1,2,4,5 (4 correct) Wrong: i=3 only (predicted +1, true -1)

$$\epsilon_1 = \sum_{i: \text{wrong}} D_1(i) = D_1(3) = 0.2$$

1=121-11=120.80.2=124=121.386=0.693

$$Z_1 = \sum_i D_1(i) \exp(-\alpha_1 y_i f_1(\mathbf{x}_i))$$ Correct: yif1=+1 → (-1)=e-0.693=0.5 Wrong: yif1=-1 → (1)=e0.693=2

Z1=40.20.5+10.22=0.4+0.4=0.8

(ii) Updated weights D2(i): Correct (i=1,2,4,5): D2(i)=0.20.50.8=0.10.8=0.125 Wrong (i=3): D2(3)=0.220.8=0.40.8=0.5

D2=[0.125,0.125,0.5,0.125,0.125]

 Sum = 40.125+0.5=1 ✓

(iii) Highest weight: Example 3 gets weight 0.5 (highest). Why? It was the only misclassified example. AdaBoost increases weights of misclassified examples to force the next weak learner to focus on them.

</details>

  

---

### QUESTION 8: Applied Computation — KNN + Bagging (4 marks)

8a. K-Nearest Neighbors (2 marks) Training data (2D):

|$\mathbf{x}$|y|
|---|---|
|[1, 2]|A|
|[2, 1]|A|
|[3, 3]|B|
|[5, 5]|B|
|[6, 4]|B|

For test point $\mathbf{x}_{\text{test}} = [2.5, 2]^T$ with k=3: (i) Find the 3 nearest neighbors using Euclidean distance. (ii) What is the predicted class (majority vote)? (iii) If we use distance-weighted voting with weight w=1/d2, what is the prediction?

8b. Bagging — Out-of-Bag Error (2 marks) A bagging ensemble with B=100 trees is trained on n=200 samples. (i) Approximately how many samples are OOB for a single tree? (ii) If a particular sample $\mathbf{x}_i$ is OOB for 37 trees, and 32 of those trees predict class A while 5 predict class B, what is the OOB prediction for $\mathbf{x}_i$? (iii) Why is OOB error an unbiased estimate of test error, unlike training error?

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 8a. K-Nearest Neighbors

Distances from $\mathbf{x}_{\text{test}} = [2.5, 2]$:

|Train point|Class|d=(x1-2.5)2+(x2-2)2|
|---|---|---|
|[1, 2]|A|(-1.5)2+02=1.5|
|[2, 1]|A|(-0.5)2+(-1)2=1.251.118|
|[3, 3]|B|0.52+12=1.251.118|
|[5, 5]|B|2.52+32=15.253.905|
|[6, 4]|B|3.52+22=16.254.031|

(i) 3 Nearest Neighbors:

1. [2, 1] (A) — distance 1.118
    
2. [3, 3] (B) — distance 1.118
    
3. [1, 2] (A) — distance 1.5
    

(ii) Majority Vote: Classes: A, B, A → 2 A, 1 B → Predict A

(iii) Distance-Weighted Voting (w=1/d2):

- [2, 1] (A): w=1/1.1182=1/1.25=0.8
    
- [3, 3] (B): w=1/1.1182=0.8
    
- [1, 2] (A): w=1/1.52=1/2.250.444
    

Weighted sum:

- Class A: 0.8+0.444=1.244
    
- Class B: 0.8
    

Predict A (higher weighted sum)

---

### 8b. Bagging OOB Error

(i) OOB samples per tree: Probability a sample is not in bootstrap: (1-1/n)ne-10.368 Expected OOB samples: 0.36820074

(ii) OOB Prediction for $\mathbf{x}_i$: OOB for 37 trees: 32 predict A, 5 predict B. Majority vote among OOB trees: Predict A

(iii) Why OOB Error is Unbiased:

- Training error: Each tree is evaluated on data it was trained on → optimistically biased (overfits).
    
- OOB error: Each sample $\mathbf{x}_i$ is evaluated only on trees that never saw $\mathbf{x}_i$ during training (OOB trees). These trees are independent of $\mathbf{x}_i$ → unbiased estimate of generalization error.
    
- Equivalent to leave-one-out CV but computationally cheaper (uses existing bootstrap samples).
    

</details>

  

---

### QUESTION 9: Theory & Explanation — Decision Tree Classification (4 marks)

9a. Impurity Measures & Splitting Criteria For a binary classification problem with class proportions p and 1-p in a node, define Gini impurity G(p) and entropy H(p). Plot/describe their shapes as functions of p[0,1].

A node with 100 samples (60 class A, 40 class B) is split into two children:

- Left child: 40 samples (30 A, 10 B)
    
- Right child: 60 samples (30 A, 30 B)
    

(i) Compute the weighted Gini impurity after the split. (ii) Compute the information gain (using entropy) for this split. (iii) Which child is "purer"? Explain using both measures.

9b. Tree Construction & Overfitting Explain the recursive binary splitting algorithm for building a classification tree. What is the greedy nature of this algorithm, and why doesn't it guarantee a globally optimal tree?

Describe three methods to prevent overfitting in decision trees:

1. Pre-pruning (early stopping)
    
2. Post-pruning (cost-complexity pruning)
    
3. Ensemble methods (Random Forest)
    

For cost-complexity pruning, write the objective $C_\alpha(T) = \sum_{t \in \text{leaves}} N_t H_t + \alpha |\text{leaves}|$ and explain the role of .

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 9a. Impurity Measures

Definitions:

- Gini Impurity: G(p)=1-p2-(1-p)2=2p(1-p)
    
- Entropy: H(p)=-p2p-(1-p)2(1-p)
    

Shape (for p[0,1]):

- Both symmetric about p=0.5
    
- Maximum at p=0.5: G(0.5)=0.5, H(0.5)=1
    
- Minimum at p=0,1: G(0)=G(1)=0, H(0)=H(1)=0
    
- Entropy more "curved" — penalizes impurity more strongly near p=0.5
    

Node Split Analysis:

- Root: 100 samples, p=60/100=0.6
    

- $G_{\text{root}} = 1 - 0.6^2 - 0.4^2 = 1 - 0.36 - 0.16 = 0.48$
    
- $H_{\text{root}} = -0.6\log_2 0.6 - 0.4\log_2 0.4 \approx 0.971$
    

- Left child: 40 samples, pL=30/40=0.75
    

- GL=1-0.752-0.252=1-0.5625-0.0625=0.375
    
- HL=-0.7520.75-0.2520.250.811
    

- Right child: 60 samples, pR=30/60=0.5
    

- GR=1-0.52-0.52=0.5
    
- HR=-0.520.5-0.520.5=1
    

(i) Weighted Gini after split: $$G_{\text{split}} = \frac{40}{100} \times 0.375 + \frac{60}{100} \times 0.5 = 0.15 + 0.3 = 0.45$$

(ii) Information Gain (entropy): $$H_{\text{split}} = \frac{40}{100} \times 0.811 + \frac{60}{100} \times 1 = 0.3244 + 0.6 = 0.9244$$ $$IG = H_{\text{root}} - H_{\text{split}} = 0.971 - 0.9244 = 0.0466$$

(iii) Purer Child:

- Left child is purer:
    

- Lower Gini: 0.375<0.5
    
- Lower Entropy: 0.811<1
    
- More skewed class distribution (75/25 vs 50/50)
    

---

### 9b. Tree Construction & Overfitting

Recursive Binary Splitting Algorithm:

1. Start with all data at root node
    
2. For each feature Xj and each candidate threshold s:
    

- Split data into {Xjs} and {Xj>s}
    
- Compute weighted impurity (Gini/entropy) of children
    

4. Choose split (j*,s*) that maximizes impurity reduction (or minimizes weighted impurity)
    
5. Recursively apply to each child node
    
6. Stop when: all samples in node have same class, node size < min_samples, or max_depth reached
    

Greedy Nature:

- At each node, picks locally optimal split without considering future splits
    
- Does not explore all possible tree structures (exponentially many)
    
- Finding globally optimal tree is NP-hard
    
- Can get stuck in suboptimal trees (e.g., XOR problem needs specific first split)
    

Overfitting Prevention:

1. Pre-pruning (Early Stopping):
    

- Stop growing if: depth > max_depth, samples < min_samples_split, impurity gain < min_impurity_decrease, leaves > max_leaf_nodes
    
- Fast but may stop too early (underfitting)
    

3. Post-pruning (Cost-Complexity Pruning):
    

- Grow full tree T0
    
- For each internal node t, compute t=R(t)-R(Tt)|Tt|-1 where R = impurity, Tt = subtree
    
- Remove subtree with smallest t (weakest link)
    
- Sequence of pruned trees $T_0 \supset T_1 \supset \dots \supset T_m$ (root only)
    
- Select best via cross-validation
    
- Objective: $C_\alpha(T) = \sum_{t \in \text{leaves}} N_t \cdot \text{impurity}_t + \alpha |\text{leaves}|$
    
- = complexity penalty per leaf. Larger → simpler tree.
    

5. Ensemble Methods (Random Forest):
    

- Bagging: train many trees on bootstrap samples, average predictions
    
- Feature sampling: at each split, consider only D features
    
- Reduces variance without increasing bias
    
- Robust to overfitting even with deep trees
    

</details>

  

---

### QUESTION 10: Applied Computation — Decision Tree Classification (4 marks)

10a. Building a Small Classification Tree (2 marks) Given the following training data with 2 features (X1,X2) and binary target Y{0,1}:

|X1|X2|Y|
|---|---|---|
|1|Low|0|
|2|Low|0|
|3|Medium|1|
|4|Medium|1|
|5|High|1|
|6|High|1|

Assume the tree considers mean of each feature as candidate thresholds for continuous X1, and all binary splits for categorical X2 (e.g., {Low} vs {Medium, High}).

(i) Compute the Gini impurity of the root node. (ii) Evaluate the split X13.5 (mean of 1..6). What is the weighted Gini after this split? (iii) Evaluate the split $X_2 \in \{\text{Low}\}$ vs $\{\text{Medium, High}\}$. What is the weighted Gini? (iv) Which split would the greedy algorithm choose at the root? Why?

10b. Prediction & Pruning Decision (2 marks) Using the tree from 10a (with the chosen root split), suppose we continue splitting until each leaf is pure or has 1 sample.

(i) Draw the complete tree structure with splitting rules, leaf predictions, and number of samples per leaf. (ii) What is the training accuracy of this tree? (iii) A new sample has $X_1 = 2.5, X_2 = \text{Medium}$. Trace its path and state the predicted class. (iv) If we apply cost-complexity pruning with =0.1, would the root split be pruned? Show the calculation: $C_\alpha(T) = \sum N_t \cdot \text{error}_t + \alpha \cdot |\text{leaves}|$ where $\text{error}_t$ is misclassification rate in leaf t.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

### 10a. Building Classification Tree

Root Node:

- 6 samples: 3 class 0, 3 class 1
    
- p=0.5
    
- Gini = 1-0.52-0.52=0.5
    

Candidate Splits:

- X1 is continuous (1,2,3,4,5,6). Mean = 3.5. Split: X13.5 vs X1>3.5
    
- X2 is categorical (Low, Medium, High). Binary splits: {Low} vs {Med,High}, {Low,Med} vs {High}
    

(ii) Split X13.5:

- Left (X13.5): samples {1,2,3} → labels {0,0,1}
    

- 2 class 0, 1 class 1 → p=1/3
    
- $G_{\text{left}} = 1 - (2/3)^2 - (1/3)^2 = 1 - 4/9 - 1/9 = 4/9 \approx 0.444$
    

- Right (X1>3.5): samples {4,5,6} → labels {1,1,1}
    

- 3 class 1, 0 class 0 → p=1
    
- $G_{\text{right}} = 1 - 1^2 - 0^2 = 0$
    

- Weighted Gini = 360.444+360=0.222
    

(iii) Split $X_2 \in \{\text{Low}\}$ vs $\{\text{Med,High}\}$:

- Left (Low): samples {1,2} → labels {0,0}
    

- 2 class 0 → p=0 → $G_{\text{left}} = 0$
    

- Right (Med,High): samples {3,4,5,6} → labels {1,1,1,1}
    

- 4 class 1 → p=1 → $G_{\text{right}} = 0$
    

- Weighted Gini = 260+460=0
    

(iv) Greedy Choice:

- X13.5: weighted Gini = 0.222
    
- $X_2 = \text{Low}$: weighted Gini = 0.0 (perfect split!)
    
- Choose $X_2 = \text{Low}$ split — minimizes impurity (maximizes purity)
    

---

### 10b. Prediction & Pruning

(i) Complete Tree:

Root: X2 == Low?

├── Yes (X2=Low): Leaf 1 → Class 0 (2 samples: 1,2)

└── No (X2∈{Med,High}): Leaf 2 → Class 1 (4 samples: 3,4,5,6)

Both leaves are pure. No further splits needed.

(ii) Training Accuracy:

- All 6 samples correctly classified → 100% accuracy (6/6)
    

(iii) New Sample: $X_1 = 2.5, X_2 = \text{Medium}$

- Root: X2 == Low? → No (Medium ≠ Low)
    
- Go to right leaf → Predict Class 1
    

(iv) Cost-Complexity Pruning with =0.1:

Full Tree (2 leaves):

- Leaf 1: 2 samples, error = 0/2 = 0
    
- Leaf 2: 4 samples, error = 0/4 = 0
    
- $C_\alpha(\text{full}) = \sum N_t \cdot \text{error}_t + \alpha \cdot |\text{leaves}| = 2 \times 0 + 4 \times 0 + 0.1 \times 2 = 0.2$
    

Root-Only Tree (1 leaf, majority class):

- Root: 6 samples, majority = Class 1 (3 vs 3, tie-break to 1 or either)
    
- If predict 1: error = 3/6 = 0.5 (3 zeros misclassified)
    
- $C_\alpha(\text{root}) = 6 \times 0.5 + 0.1 \times 1 = 3.0 + 0.1 = 3.1$
    

Decision: $C_\alpha(\text{full}) = 0.2 < 3.1 = C_\alpha(\text{root})$ → Do NOT prune the root split.

The split dramatically reduces error (from 0.5 to 0) at cost of 1 extra leaf. The penalty =0.1 is too small to justify removing such a beneficial split.

</details>

  

---

## Topic Coverage Checklist

|Topic|Theory/Derivation|Applied Computation|
|---|---|---|
|PCA|Q1a, Q2a (conceptual)|Q4a|
|GMM|Q1b, Q2a (conceptual)|Q4b|
|SVM|Q2a (derivation)|Q5a|
|Neural Networks|Q2b (derivation)|Q5b|
|Clustering (K-means/DBSCAN)|Q3a (derivation)|Q6|
|Boosting (AdaBoost)|Q3b (derivation)|Q7b|
|Bagging/RF|Q1a (conceptual)|Q7a, Q8b|
|KNN|-|Q8a|
|Decision Trees (Classification)|Q9a, Q9b|Q10a, Q10b|
|Decision Trees (Regression)|Q5a, Q5b (from midterm)|Q5a, Q5b|

---

## Exam Strategy Tips (from Midterm Pattern)

1. Time allocation: ~24 min per 4-mark question, ~12 min per 2-mark part
    
2. Show all work: Numerical questions require step-by-step calculations
    
3. Derivations: Start from first principles, state assumptions, show each step
    
4. Calculator use: Pre-compute common values (e^0.693=2, √5≈2.236, etc.)
    
5. Mention logic: "Clearly mention your logic in the answer sheet" — explain reasoning, not just formulas
    
6. Units & dimensions: Check that gradients, scores, probabilities have correct dimensions
    

---

Generated based on AIT 511 Mid Term (2026-27) question patterns for the 9 ML topics: PCA, GMM, SVM, Neural Networks, Clustering, KNN, Boosting, Bagging/Random Forest, Decision Trees (Classification & Regression).

---

# INSTRUCTOR'S SAMPLE QUESTIONS (End-Term)

From: "ML End term sample questions.pdf" — provided by instructor

---

### SAMPLE QUESTION 1: Neural Network vs SVM for Non-Linear Classification (Theory/Explanation)

1. Consider a set of data points, which are not linearly separable.

|Input x1|Input x2|Output y|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|0|

Explain how a neural network can be designed to solve this classification problem. Clearly describe the architecture, activation functions, and learning process. Also, explain how the same problem can be solved using a support vector machine, including the role of kernel functions. Compare both approaches with respect to model capacity, decision boundary, and weight update mechanism. (No mathematical derivations required.)

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Neural Network Approach:

Architecture:

- Input layer: 2 neurons (x₁, x₂)
    
- Hidden layer: At least 2 neurons with non-linear activation (e.g., sigmoid, tanh, ReLU)
    
- Output layer: 1 neuron with sigmoid activation for binary classification
    

Why this works: The XOR problem is not linearly separable. A single-layer perceptron cannot solve it. With one hidden layer of 2+ neurons, the network can create a non-linear decision boundary. The hidden layer transforms the input space into a feature space where the classes become linearly separable.

Activation Functions:

- Hidden: Sigmoid (σ(z) = 1/(1+e⁻ᶻ)) or tanh or ReLU — introduces non-linearity
    
- Output: Sigmoid — outputs probability p(y=1|x)
    

Learning Process:

1. Initialize weights randomly (small values)
    
2. Forward pass: compute predictions
    
3. Compute loss (Binary Cross-Entropy)
    
4. Backpropagation: compute gradients ∂L/∂W, ∂L/∂b
    
5. Update weights: W ← W - η∂L/∂W
    
6. Repeat until convergence
    

SVM Approach:

Kernel Trick:

- Map input to higher-dimensional space where data becomes linearly separable
    
- For XOR, polynomial kernel K(x,y) = (x·y + c)² or RBF kernel K(x,y) = exp(-γ‖x-y‖²) works
    
- RBF kernel with appropriate γ creates circular/elliptical decision boundaries
    

Comparison:

|Aspect|Neural Network|SVM (Kernel)|
|---|---|---|
|Model Capacity|High (universal approximator with enough neurons)|Controlled by kernel choice & C parameter|
|Decision Boundary|Learned automatically via hidden units|Determined by support vectors & kernel|
|Weight Update|Gradient descent (iterative, all weights)|Quadratic programming (solves for αᵢ, only SVs matter)|
|Training|Iterative, may get stuck in local minima|Convex optimization → global optimum|
|Interpretability|Low (black box)|Medium (support vectors are interpretable)|
|Hyperparameters|Architecture, η, activation, layers|Kernel, C, γ (for RBF)|

Key Insight: Both can solve XOR. NN learns features automatically; SVM relies on predefined kernel. NN scales better to large datasets; SVM excels with small/medium data and clear margin.

</details>

  

---

### SAMPLE QUESTION 2: PCA — Covariance, Eigenvalues, Principal Component (Computation)

2. Given the data points X = {(1, 2), (3, 4), (2, 1), (−1, 0)}

(a) Compute the covariance matrix of the mean-centered data matrix. Determine the eigenvalues and eigenvectors.

(b) Identify the first principal component (normalized).

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Step 1: Mean-center the data Data points: (1,2), (3,4), (2,1), (-1,0) Mean: μ = ((1+3+2-1)/4, (2+4+1+0)/4) = (5/4, 7/4) = (1.25, 1.75)

Centered data:

- x₁ = (1-1.25, 2-1.75) = (-0.25, 0.25)
    
- x₂ = (3-1.25, 4-1.75) = (1.75, 2.25)
    
- x₃ = (2-1.25, 1-1.75) = (0.75, -0.75)
    
- x₄ = (-1-1.25, 0-1.75) = (-2.25, -1.75)
    

Data matrix (centered): X̃ = [[-0.25, 0.25], [1.75, 2.25], [0.75, -0.75], [-2.25, -1.75]]

Step 2: Covariance matrix C = (1/(n-1)) X̃ᵀ X̃ = (1/3) X̃ᵀ X̃

X̃ᵀ X̃ = [(-0.25)² + (1.75)² + (0.75)² + (-2.25)²,  (-0.25)(0.25) + (1.75)(2.25) + (0.75)(-0.75) + (-2.25)(-1.75)] [(0.25)(-0.25) + (2.25)(1.75) + (-0.75)(0.75) + (-1.75)(-2.25),  (0.25)² + (2.25)² + (-0.75)² + (-1.75)²]

= [0.0625 + 3.0625 + 0.5625 + 5.0625,  -0.0625 + 3.9375 - 0.5625 + 3.9375] [-0.0625 + 3.9375 - 0.5625 + 3.9375,  0.0625 + 5.0625 + 0.5625 + 3.0625]

= [8.75,  7.25] [7.25,  8.75]

C = (1/3) [[8.75, 7.25], [7.25, 8.75]] = [[2.9167, 2.4167], [2.4167, 2.9167]]

Step 3: Eigenvalues and eigenvectors For matrix [[a, b], [b, a]], eigenvalues: λ₁ = a+b, λ₂ = a-b Eigenvectors: v₁ = [1/√2, 1/√2]ᵀ, v₂ = [1/√2, -1/√2]ᵀ

λ₁ = 2.9167 + 2.4167 = 5.3334 λ₂ = 2.9167 - 2.4167 = 0.5

Normalized eigenvectors: v₁ = [1/√2, 1/√2]ᵀ ≈ [0.7071, 0.7071]ᵀ v₂ = [1/√2, -1/√2]ᵀ ≈ [0.7071, -0.7071]ᵀ

(b) First Principal Component: PC1 = v₁ = [0.7071, 0.7071]ᵀ (direction of maximum variance) Variance captured = λ₁ = 5.3334 (out of total 5.8334 ≈ 91.4%)

Interpretation: PC1 points along the line x₁ = x₂ (45° line), capturing the dominant correlation between the two features.

</details>

  

---

### SAMPLE QUESTION 3: 3-NN Classification (Computation)

3. Given the data points:

|Input x1|Input x2|Output y|
|---|---|---|
|0.5|0|0|
|0.5|1|0|
|1|0|1|
|1.5|1|0|
|2|0|1|
|3|3|0|

Perform 3-NN to find the output for a new data point (1, 1).

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Compute Euclidean distances from (1, 1):

|Point|(x₁, x₂)|y|Distance d = √((x₁-1)² + (x₂-1)²)|
|---|---|---|---|
|1|(0.5, 0)|0|√(0.5² + 1²) = √1.25 ≈ 1.118|
|2|(0.5, 1)|0|√(0.5² + 0²) = 0.5|
|3|(1, 0)|1|√(0² + 1²) = 1.0|
|4|(1.5, 1)|0|√(0.5² + 0²) = 0.5|
|5|(2, 0)|1|√(1² + 1²) = √2 ≈ 1.414|
|6|(3, 3)|0|√(2² + 2²) = √8 ≈ 2.828|

3 Nearest Neighbors (smallest distances):

1. (0.5, 1) — distance 0.5 — class 0
    
2. (1.5, 1) — distance 0.5 — class 0
    
3. (1, 0) — distance 1.0 — class 1
    

Majority vote: 2 votes for class 0, 1 vote for class 1 → Predicted class: 0

Alternative — Distance-weighted voting (w = 1/d²):

- (0.5, 1): w = 1/0.5² = 4.0, class 0
    
- (1.5, 1): w = 1/0.5² = 4.0, class 0
    
- (1, 0): w = 1/1.0² = 1.0, class 1
    

Weighted sum: Class 0 = 8.0, Class 1 = 1.0 → Still predicts 0

</details>

  

---

### SAMPLE QUESTION 4: GMM — Responsibilities and Parameter Updates (Computation)

4. Consider a 1-dimensional dataset modeled by a two-component GMM with mixing coefficients: w₁ = 0.75, w₂ = 0.25

Gaussian parameters: μ₁ = 0, σ₁² = 1 μ₂ = 3, σ₂² = 4

For a data point x = 1: (a) Compute the responsibilities p(G=1|x) and p(G=2|x). Which component assigns higher probability? (b) Compute the updated parameters based on the responsibilities.

Hint: p(G=k|x) = p(G=k)p(x|G=k) / Σⱼ p(G=j)p(x|G=j) wₖ = (1/N) Σₙ p(G=k|xₙ), μₖ = Σₙ p(G=k|xₙ)xₙ / Σₙ p(G=k|xₙ), σₖ² = Σₙ p(G=k|xₙ)(xₙ-μₖ)² / Σₙ p(G=k|xₙ)

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Part (a): Responsibilities for x = 1

Gaussian PDFs: N(x|μ₁=0, σ₁=1) = (1/√(2π)) e^(-(1-0)²/2) = (1/√(2π)) e^(-0.5) ≈ 0.3989 × 0.6065 ≈ 0.2420 N(x|μ₂=3, σ₂=2) = (1/(2√(2π))) e^(-(1-3)²/8) = (1/(2√(2π))) e^(-4/8) = (0.1995) e^(-0.5) ≈ 0.1995 × 0.6065 ≈ 0.1210

Numerators (prior × likelihood): num₁ = w₁ × N(x|μ₁,σ₁) = 0.75 × 0.2420 = 0.1815 num₂ = w₂ × N(x|μ₂,σ₂) = 0.25 × 0.1210 = 0.03025

Normalization: sum = 0.1815 + 0.03025 = 0.21175

Responsibilities: γ₁ = p(G=1|x=1) = 0.1815 / 0.21175 ≈ 0.857 γ₂ = p(G=2|x=1) = 0.03025 / 0.21175 ≈ 0.143

Component 1 assigns higher probability (85.7% vs 14.3%) — point x=1 is closer to μ₁=0.

Part (b): Parameter Updates

Note: For a single point, the "updated" parameters using this point's responsibilities would be:

- N = 1 (single data point)
    
- γ₁ ≈ 0.857, γ₂ ≈ 0.143
    

Updated weights: w₁_new = γ₁/1 = 0.857 w₂_new = γ₂/1 = 0.143

Updated means: μ₁_new = (γ₁ × 1) / γ₁ = 1 μ₂_new = (γ₂ × 1) / γ₂ = 1

Updated variances: σ₁²_new = (γ₁ × (1-1)²) / γ₁ = 0 σ₂²_new = (γ₂ × (1-1)²) / γ₂ = 0

Note: With only one data point, the variances collapse to 0. In practice, M-step uses the full dataset (all N points) to update parameters: wₖ = (1/N) Σₙ γₙₖ μₖ = Σₙ γₙₖ xₙ / Σₙ γₙₖ σₖ² = Σₙ γₙₖ (xₙ - μₖ)² / Σₙ γₙₖ

</details>

  

---

### SAMPLE QUESTION 5: K-Means with Different Initializations (Computation + Analysis)

5. A dataset has the following six 2D data points: X = {(1,2), (2,1), (4,5), (5,4), (9,10), (10,9)}

User 1 runs K-means with k=2 and initial centroids: C₁ = (2,1), C₂ = (9,10) User 2 runs K-means with k=2, but initial centroids: C₁ = (4,5), C₂ = (5,4)

For both cases, perform one full iteration of K-means (assignment step and update step) using Euclidean distance and find the updated centroids. Compute the WCSS for the new clusters after the update step. Discuss which is a better cluster.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Data Points: A: (1,2), B: (2,1), C: (4,5), D: (5,4), E: (9,10), F: (10,9)

---

User 1: Initial C₁ = (2,1), C₂ = (9,10)

Assignment Step:

|Point|Dist to C₁(2,1)|Dist to C₂(9,10)|Cluster|
|---|---|---|---|
|A(1,2)|√((1-2)²+(2-1)²) = √2 ≈ 1.414|√((1-9)²+(2-10)²) = √128 ≈ 11.31|1|
|B(2,1)|0|√((2-9)²+(1-10)²) = √128 ≈ 11.31|1|
|C(4,5)|√((4-2)²+(5-1)²) = √20 ≈ 4.472|√((4-9)²+(5-10)²) = √50 ≈ 7.071|1|
|D(5,4)|√((5-2)²+(4-1)²) = √18 ≈ 4.243|√((5-9)²+(4-10)²) = √52 ≈ 7.211|1|
|E(9,10)|√((9-2)²+(10-1)²) = √130 ≈ 11.40|0|2|
|F(10,9)|√((10-2)²+(9-1)²) = √128 ≈ 11.31|√((10-9)²+(9-10)²) = √2 ≈ 1.414|2|

Cluster 1: {A, B, C, D} = {(1,2), (2,1), (4,5), (5,4)} Cluster 2: {E, F} = {(9,10), (10,9)}

Update Step (new centroids): C₁_new = mean of Cluster 1 = ((1+2+4+5)/4, (2+1+5+4)/4) = (12/4, 12/4) = (3, 3) C₂_new = mean of Cluster 2 = ((9+10)/2, (10+9)/2) = (9.5, 9.5)

WCSS: Cluster 1: ‖(1,2)-(3,3)‖² + ‖(2,1)-(3,3)‖² + ‖(4,5)-(3,3)‖² + ‖(5,4)-(3,3)‖² = (4+1) + (1+4) + (1+4) + (4+1) = 5 + 5 + 5 + 5 = 20 Cluster 2: ‖(9,10)-(9.5,9.5)‖² + ‖(10,9)-(9.5,9.5)‖² = (0.25+0.25) + (0.25+0.25) = 0.5 + 0.5 = 1 Total WCSS = 21

---

User 2: Initial C₁ = (4,5), C₂ = (5,4)

Assignment Step:

|Point|Dist to C₁(4,5)|Dist to C₂(5,4)|Cluster|
|---|---|---|---|
|A(1,2)|√((1-4)²+(2-5)²) = √18 ≈ 4.243|√((1-5)²+(2-4)²) = √20 ≈ 4.472|1|
|B(2,1)|√((2-4)²+(1-5)²) = √20 ≈ 4.472|√((2-5)²+(1-4)²) = √18 ≈ 4.243|2|
|C(4,5)|0|√((4-5)²+(5-4)²) = √2 ≈ 1.414|1|
|D(5,4)|√((5-4)²+(4-5)²) = √2 ≈ 1.414|0|2|
|E(9,10)|√((9-4)²+(10-5)²) = √50 ≈ 7.071|√((9-5)²+(10-4)²) = √52 ≈ 7.211|1|
|F(10,9)|√((10-4)²+(9-5)²) = √52 ≈ 7.211|√((10-5)²+(9-4)²) = √50 ≈ 7.071|2|

Cluster 1: {A, C, E} = {(1,2), (4,5), (9,10)} Cluster 2: {B, D, F} = {(2,1), (5,4), (10,9)}

Update Step (new centroids): C₁_new = mean of Cluster 1 = ((1+4+9)/3, (2+5+10)/3) = (14/3, 17/3) ≈ (4.667, 5.667) C₂_new = mean of Cluster 2 = ((2+5+10)/3, (1+4+9)/3) = (17/3, 14/3) ≈ (5.667, 4.667)

WCSS: Cluster 1: ‖(1,2)-(4.667,5.667)‖² + ‖(4,5)-(4.667,5.667)‖² + ‖(9,10)-(4.667,5.667)‖² = (13.44+13.44) + (0.44+0.44) + (18.78+18.78) ≈ 26.88 + 0.88 + 37.56 = 65.32 Cluster 2: ‖(2,1)-(5.667,4.667)‖² + ‖(5,4)-(5.667,4.667)‖² + ‖(10,9)-(5.667,4.667)‖² = (13.44+13.44) + (0.44+0.44) + (18.78+18.78) = 65.32 Total WCSS = 130.64

---

Discussion: Which is better?

User 1's clustering is far better:

- WCSS = 21 vs 130.64 (much lower)
    
- Clusters correspond to the natural groups in the data: {(1,2),(2,1),(4,5),(5,4)} and {(9,10),(10,9)}
    
- The two groups are well-separated: first group around (3,3), second around (9.5,9.5)
    

User 2's clustering is poor:

- Initial centroids (4,5) and (5,4) are too close and both lie in the first natural cluster
    
- Assignment splits the first natural group into two, and the second natural group into two
    
- Results in interleaved clusters with high WCSS
    

Lesson: K-means is sensitive to initialization. Good initialization (e.g., K-means++) spreads initial centroids. User 1's initialization accidentally captured the two natural clusters; User 2's initialization was in the same region.

</details>

  

---

# ADDITIONAL PRACTICE QUESTIONS (Similar Patterns)

---

### QUESTION 11: Neural Network vs SVM — Extended (Theory/Explanation)

11a. For the XOR problem (4 points: (0,0)→0, (0,1)→1, (1,0)→1, (1,1)→0), draw the decision boundary that a 2-hidden-neuron sigmoid neural network would learn. Explain how the hidden layer neurons create this boundary.

11b. With an RBF kernel SVM, how does the parameter γ (gamma) affect the decision boundary for XOR? What happens when γ → 0 and when γ → ∞?

11c. Compare training time complexity:

- NN: O(iterations × epochs × n × d × h) where h = hidden units
    
- SVM: O(n²) to O(n³) for kernel methods When would you prefer each?
    

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

11a. NN Decision Boundary for XOR:

- Hidden neuron 1: learns "x₁ AND NOT x₂" or similar — activates for (1,0)
    
- Hidden neuron 2: learns "NOT x₁ AND x₂" — activates for (0,1)
    
- Output neuron: OR of hidden neurons → activates for (1,0) or (0,1)
    
- Decision boundary: Two perpendicular lines forming a cross, or a curved boundary approximating the XOR region
    

11b. RBF Kernel γ Effect:

- γ → 0: Kernel becomes very wide → all points similar → decision boundary nearly linear (underfitting)
    
- γ → ∞: Kernel becomes very narrow → each point only similar to itself → decision boundary overfits (memorizes training points)
    
- Optimal γ: Creates smooth non-linear boundary separating the two XOR classes
    

11c. Training Time Preference:

- Prefer NN when: Large n (>10K), high-dimensional data (images, text), need feature learning, online learning
    
- Prefer SVM when: Small/medium n (<10K), clear margin exists, interpretability of support vectors needed, limited compute for training
    

</details>

  

---

### QUESTION 12: PCA — Variance Explained & Reconstruction (Computation + Theory)

12. A centered 3D dataset has eigenvalues λ₁ = 8, λ₂ = 3, λ₃ = 1.

(a) What fraction of total variance is captured by the first two PCs? (b) If a point x = [3, 1, 2]ᵀ is projected onto PC1 = [1, 0, 0]ᵀ and PC2 = [0, 1, 0]ᵀ, what is its 2D representation? (c) What is the reconstruction MSE if we keep only PC1 and PC2? (d) Suppose we standardize the features first (correlation matrix PCA). How do the PCs change?

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

(a) Fraction of variance by first 2 PCs: Total variance = 8 + 3 + 1 = 12 FVE₂ = (8 + 3) / 12 = 11/12 ≈ 91.67%

(b) 2D representation: PC1 score: [1, 0, 0] · [3, 1, 2] = 3 PC2 score: [0, 1, 0] · [3, 1, 2] = 1 2D coords: z = [3, 1]ᵀ

(c) Reconstruction MSE with 2 PCs: Discarded variance = λ₃ = 1 MSE = λ₃ = 1

(d) Correlation matrix PCA (standardized):

- Standardize: each feature → mean 0, variance 1
    
- Correlation matrix R has 1s on diagonal
    
- PCs of R are different from PCs of covariance C
    
- Features with originally large variance no longer dominate
    
- PCs now reflect correlation structure rather than variance magnitude
    
- Use when features have different units (e.g., cm, kg, $)
    

</details>

  

---

### QUESTION 13: KNN — Weighted Voting & Curse of Dimensionality (Computation + Theory)

13. Training data: A(0,0)→class 0, B(1,0)→class 1, C(0,1)→class 1, D(1,1)→class 0. Test point: (0.5, 0.5).

(a) 1-NN prediction? (b) 3-NN majority vote? (c) 3-NN distance-weighted (w = 1/d)? (d) Explain the curse of dimensionality for KNN. What happens to distances as d → ∞?

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Distances from (0.5, 0.5):

- A(0,0): √(0.5²+0.5²) = √0.5 ≈ 0.707
    
- B(1,0): √(0.5²+0.5²) = √0.5 ≈ 0.707
    
- C(0,1): √(0.5²+0.5²) = √0.5 ≈ 0.707
    
- D(1,1): √(0.5²+0.5²) = √0.5 ≈ 0.707
    

All 4 points equidistant!

(a) 1-NN: Tie! (random or first encountered) (b) 3-NN: All 4 equidistant. 2 class 0, 2 class 1 → tie. (c) Weighted: All weights equal (same distance) → same as majority.

Curse of Dimensionality: As d → ∞:

- Volume of space grows exponentially
    
- Data becomes sparse
    
- Distance to nearest neighbor → distance to farthest neighbor (all distances converge)
    
- Relative contrast: (d_max - d_min)/d_min → 0
    
- KNN loses discriminative power — all points appear equally distant
    
- Solution: Dimensionality reduction (PCA), feature selection, or use metric learning
    

</details>

  

---

### QUESTION 14: GMM — EM Algorithm Steps (Theory + Computation)

14. A 2-component 1D GMM has current parameters: w₁ = 0.4, μ₁ = 0, σ₁ = 1 w₂ = 0.6, μ₂ = 5, σ₂ = 2

Data points: {0.5, 1.0, 4.5, 5.5}

Perform one E-step: Compute the responsibility matrix γ (4 points × 2 components). Show calculations for the first point (0.5).

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

For x = 0.5: N(0.5|0,1) = (1/√(2π)) e^(-0.5²/2) = 0.3521 N(0.5|5,2) = (1/(2√(2π))) e^(-(0.5-5)²/8) = 0.1995 × e^(-4.5²/8) = 0.1995 × e^(-2.531) = 0.0158

num₁ = 0.4 × 0.3521 = 0.1408 num₂ = 0.6 × 0.0158 = 0.00948 sum = 0.1503

γ₁ = 0.1408/0.1503 ≈ 0.937 γ₂ = 0.00948/0.1503 ≈ 0.063

Full responsibility matrix (approximate):

|x|γ₁ (comp 1)|γ₂ (comp 2)|
|---|---|---|
|0.5|0.937|0.063|
|1.0|0.88|0.12|
|4.5|0.08|0.92|
|5.5|0.02|0.98|

Points 0.5, 1.0 → mostly component 1 (μ=0) Points 4.5, 5.5 → mostly component 2 (μ=5)

</details>

  

---

### QUESTION 15: K-Means — Multiple Iterations & Convergence (Computation)

15. 1D data: {1, 3, 4, 8, 9, 11}. k=2. Initial centroids: μ₁=2, μ₂=10.

Perform K-means until convergence. Show assignments and centroids at each iteration. Compute final WCSS.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Iteration 1: Assignment: C₁={1,3,4} (dist to 2 < dist to 10), C₂={8,9,11} Update: μ₁ = (1+3+4)/3 = 8/3 ≈ 2.667, μ₂ = (8+9+11)/3 = 28/3 ≈ 9.333

Iteration 2: Assignment: C₁={1,3,4} (dist to 2.667 < dist to 9.333), C₂={8,9,11} Update: μ₁ = 2.667, μ₂ = 9.333

Converged! Assignments unchanged.

Final WCSS: C₁: (1-2.667)² + (3-2.667)² + (4-2.667)² = 2.78 + 0.11 + 1.78 = 4.67 C₂: (8-9.333)² + (9-9.333)² + (11-9.333)² = 1.78 + 0.11 + 2.78 = 4.67 Total = 9.33

</details>

  

---

### QUESTION 16: Decision Tree — Information Gain & Pruning (Computation)

16. Dataset: 8 samples, 4 features (A,B,C,D binary), target Y.

Root: 5 class 0, 3 class 1. Split on A: Left (A=0): 4 samples (4 class 0, 0 class 1). Right (A=1): 4 samples (1 class 0, 3 class 1).

(a) Compute root entropy. (b) Compute weighted entropy after split on A. (c) Information Gain. (d) If we prune this split (α=0.2), would we keep it? C_α = N×error + α×leaves.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

(a) Root entropy: p = 5/8 = 0.625 H = -0.625 log₂ 0.625 - 0.375 log₂ 0.375 ≈ 0.954

(b) Weighted entropy after split: Left: p=0 → H=0. Right: p=3/4=0.75 → H = -0.75 log₂ 0.75 - 0.25 log₂ 0.25 ≈ 0.811 Weighted H = (4/8)×0 + (4/8)×0.811 = 0.406

(c) IG = 0.954 - 0.406 = 0.548

(d) Pruning decision: Full tree (2 leaves): Left error=0/4=0, Right error=1/4=0.25 C_α(full) = 4×0 + 4×0.25 + 0.2×2 = 1.0 + 0.4 = 1.4

Root only (1 leaf): Majority class 0 (5 vs 3). Error = 3/8 = 0.375 C_α(root) = 8×0.375 + 0.2×1 = 3.0 + 0.2 = 3.2

1.4 < 3.2 → Keep the split (dont prune)

</details>

  

---

### QUESTION 17: Ensemble Methods — Bagging vs Boosting vs RF (Theory)

17. Explain the key differences between Bagging, Random Forest, and AdaBoost in terms of: (a) Base learner training (parallel vs sequential) (b) Weighting of training examples (c) Aggregation method (d) How each reduces overfitting (e) Sensitivity to outliers/noise

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

|Aspect|Bagging|Random Forest|AdaBoost|
|---|---|---|---|
|Training|Parallel (independent)|Parallel|Sequential (dependent)|
|Example weights|Equal (bootstrap)|Equal (bootstrap)|Adaptive (misclassified ↑ weight)|
|Feature sampling|All features|Random subset (√D)|All features|
|Aggregation|Average (reg) / Vote (clf)|Average / Vote|Weighted vote (αₜ)|
|Overfitting reduction|Variance reduction via averaging|Variance reduction + decorrelation|Converts weak → strong learner|
|Outlier sensitivity|Moderate|Low (feature sampling)|High (outliers get high weights)|
|Bias|Same as base learner|Same as base learner|Reduces bias iteratively|

Key Insights:

- Bagging & RF: reduce variance (parallel, independent trees)
    
- AdaBoost: reduces bias (sequential, focuses on hard examples)
    
- RF decorrelates trees via feature sampling → better variance reduction than bagging
    
- AdaBoost most sensitive to noise/outliers (they get highest weights)
    

</details>

  

---

### QUESTION 18: SVM — Soft Margin & Kernel Design (Theory + Computation)

18. Consider soft-margin SVM with C=1. For a point with y=+1, the decision function gives w·x + b = 0.3.

(a) What is the margin violation? What is ξ (slack variable)? (b) If this point were a support vector, what would be its α value range? (c) Design a kernel for data that lies on a circle centered at origin (class 0 inside, class 1 outside).

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

(a) Margin violation: y(w·x + b) = +1 × 0.3 = 0.3 Constraint: y(w·x + b) ≥ 1 - ξ 0.3 ≥ 1 - ξ → ξ ≥ 0.7 Slack ξ = 0.7 (point inside margin)

(b) Support vector α range: For soft margin: 0 ≤ α ≤ C If on margin boundary (ξ=0): α ∈ (0, C] If inside margin (ξ>0): α = C (upper bound) Since ξ=0.7 > 0, α = C = 1

(c) Circular decision boundary kernel: Map to 3D: φ(x) = [x₁, x₂, x₁² + x₂²] Linear separator in 3D: w₁x₁ + w₂x₂ + w₃(x₁² + x₂²) + b = 0 → Circle equation!

Explicit kernel: K(x, y) = (x·y) + (x·y)² + c  (polynomial degree 2) Or RBF kernel K(x,y) = exp(-γ‖x-y‖²) can also create circular boundaries with appropriate γ.

</details>

  

---

### QUESTION 19: Bias-Variance Tradeoff in Ensemble Methods (Theory)

19. Decompose the expected test error of an ensemble into Bias² + Variance + Noise.

(a) How does bagging affect each term? (Assume base learner has high variance, low bias) (b) How does boosting affect each term? (Assume base learner has high bias, low variance) (c) Why does Random Forest often outperform bagging? Explain via variance reduction.

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

Error Decomposition: E[(ŷ - y)²] = Bias²(ŷ) + Var(ŷ) + σ²_noise

(a) Bagging (high variance base learner):

- Bias: ≈ unchanged (same as base learner)
    
- Variance: Reduced by factor ~ρ/B where ρ = tree correlation, B = #trees
    
- Noise: unchanged
    
- Best for: high-variance learners (deep trees)
    

(b) Boosting (high bias base learner):

- Bias: Reduced iteratively (each learner corrects previous errors)
    
- Variance: May increase slightly (sequential dependence)
    
- Best for: high-bias learners (stumps/shallow trees)
    

(c) RF vs Bagging variance: Bagging: Var_avg = (1/B)Var + (1-1/B)Cov RF: Feature sampling → Cov ↓ → lower correlation ρ Even if individual trees have slightly higher variance (due to fewer features), the reduced correlation dominates → lower ensemble variance.

RF trees are "less similar" → averaging more effective.

</details>

  

---

### QUESTION 20: Comprehensive — End-to-End ML Pipeline (Applied)

20. You have a dataset with 1000 samples, 50 features (mixed continuous/categorical), binary classification. Classes are imbalanced (90% class 0, 10% class 1).

Design an ML pipeline covering: (a) Preprocessing for mixed features (b) Handling class imbalance (c) Model selection among: Logistic Regression, SVM (RBF), Random Forest, Neural Network (d) Evaluation metrics appropriate for imbalance (e) Cross-validation strategy

<details>

<summary><strong>🔽 Detailed Answer — Click to Expand</strong></summary>

  

(a) Preprocessing:

- Continuous: Standardize (mean 0, var 1) — critical for LR, SVM, NN
    
- Categorical: One-hot encoding or target encoding
    
- Missing values: Impute (median for continuous, mode for categorical)
    
- Feature selection: Remove low-variance, high-correlation features
    

(b) Class Imbalance:

- Resampling: SMOTE (oversample minority), Tomek links (undersample majority)
    
- Class weights: Set class_weight='balanced' in LR, SVM, RF
    
- Threshold tuning: Adjust decision threshold from 0.5 (e.g., optimize F1)
    
- Evaluation: Never use accuracy!
    

(c) Model Selection:

|Model|Pros|Cons|Try First?|
|---|---|---|---|
|Logistic Regression|Interpretable, calibrated probs, fast|Linear boundary|Baseline|
|SVM (RBF)|Good for non-linear, small/med data|Slow, sensitive to γ, C|If LR fails|
|Random Forest|Handles mixed, robust, feature importance|Many trees, less interpretable|Strong default|
|Neural Network|Learns features, scales to big data|Needs tuning, overfits small data|If large data|

Start with: RF (robust default) + LR (baseline) → compare.

(d) Evaluation Metrics:

- Primary: F1-score (macro/weighted), AUC-ROC, AUC-PR
    
- Secondary: Precision@K, Recall@K, Balanced Accuracy
    
- Confusion matrix: Check per-class performance
    

(e) Cross-Validation:

- Stratified K-Fold (preserves class ratio in each fold)
    
- K=5 or 10 (10 for more stable estimates)
    
- Nested CV for hyperparameter tuning (inner loop for tuning, outer for evaluation)
    
- Time series? Use TimeSeriesSplit instead
    

</details>

  

---

## Updated Topic Coverage Checklist

|Topic|Theory/Derivation|Applied Computation|
|---|---|---|
|PCA|Q1a, Q11a, Q12, Q18c|Q2, Q4a, Q12|
|GMM|Q1b, Q14, Q18c|Q4b, Q14|
|SVM|Q2a, Q11a, Q17, Q18|Q5a, Q11a, Q18|
|Neural Networks|Q2b, Q11a, Q19|Q5b, Q11a, Q19|
|Clustering (K-means/DBSCAN)|Q3a, Q19, Q20|Q6, Q15|
|Boosting (AdaBoost)|Q3b, Q17, Q19|Q7b, Q17|
|Bagging/RF|Q1a, Q17, Q19|Q7a, Q8b, Q17, Q20|
|KNN|Q13, Q19|Q3, Q8a, Q13|
|Decision Trees (Clf)|Q9, Q16, Q17|Q10, Q16, Q20|
|Decision Trees (Reg)|Q5a, Q5b (midterm)|Q5a, Q5b|
|End-term Sample Qs|S1, S2a, S4a, S5|S2b, S3, S4b, S5|

---

## Key Patterns from Instructor's Sample Questions

|Pattern|Sample Q|Your Practice Q|
|---|---|---|
|Theory: NN vs SVM|S1|Q11, Q1|
|Computation: PCA|S2|Q2, Q4a, Q12|
|Computation: KNN|S3|Q3, Q8a, Q13|
|Computation: GMM|S4|Q4b, Q14|
|Computation: K-means|S5|Q6a, Q15|
|Theory: Ensemble|-|Q17, Q19|
|Theory: Bias-Variance|-|Q19, Q20|
|Applied: Pipeline|-|Q20|

---

## Exam Strategy Tips (Combined Midterm + End-term)

1. Time allocation: Midterm ~24 min/4 marks; End-term likely similar
    
2. Show ALL steps: Numerical questions require intermediate values
    
3. Derivations: State assumptions → Lagrangian → KKT → dual
    
4. Calculator: Pre-compute e^0.693=2, √2=1.414, log₂(0.5)=-1, etc.
    
5. Mention logic: "Clearly mention your logic" — explain WHY, not just formulas
    
6. Compare methods: Questions often ask "Compare A vs B" — use tables
    
7. Check dimensions: Gradients, scores, probabilities must have correct shapes
    
8. End-term focus: More theory/explanation, less pure derivation than midterm
    

---

Generated from AIT 511 Mid Term (2026-27) + Instructor's End-term Sample Questions (ML End term sample questions.pdf) covering all 9 ML topics with detailed answers.
