# Finite-Dimensional Quantum Sub-Riemannian Curvature Collapse to $-\infty$

Companion verification repository for:

> **Lluis Eriksson** (Independent Researcher, Östersund, Sweden),  
> *Finite-Dimensional Quantum Sub-Riemannian Curvature Collapse to $-\infty$, the Sharp Dimensional Phase Transition ($d=2,3,4,\ge 5$) of Non-Commutative Entropic Ricci Curvature, and Non-Commutative Berger-Sphere Sum-of-Squares Recovery*  
> **AIRR.SCIENCE:** `ARR-2026-38JKF29N1Z8SYSCW` · `https://airr.science/papers/ARR-2026-38JKF29N1Z8SYSCW/`  
> **ARK:** `ark:/77985/arr-2026-38jkf29n1z8syscw`

## Key Results

1. **Qubit Rigidity ($d=2$, Theorem 3.1):** Every ergodic diffusive or symmetric unitary QMS on $M_2(\mathbb{C})$ reduces identically (including Carlen–Maas action and Bochner forms) to a Pauli dephasing channel $\mathcal{L}_{\boldsymbol{\gamma}}$ ($\gamma_1 \ge \gamma_2 \ge \gamma_3 \ge 0$, $\gamma_2 > 0$) satisfying $\kappa_\theta^{\mathrm{cb}}(\mathcal{L}) \ge \min_{\gamma_a>0}\frac{\gamma_1\gamma_2+\gamma_1\gamma_3+\gamma_2\gamma_3}{\gamma_1+\gamma_2+\gamma_3-\gamma_a} > 0$ for every symmetric Kubo–Ando mean $\theta$.
2. **Qutrit Sign-Flip and Universal Global Finiteness ($d=3$, Theorem 3.2):** Every ergodic diffusive generator on $M_3(\mathbb{C})$ has $\kappa_{\mathrm{BE}}^{\mathrm{sa}}(\mathcal{L}) > -\infty$ globally, yet strict negative complete curvature already occurs at $d=3$ for both octahedral $S_4$ unitary QMS ($\kappa_\theta^{\mathrm{cb}} \le -1/14$) and spin-$1$ sub-Laplacians ($\kappa_{\mathrm{BE}}^{\mathrm{sa}} \le -64/185$, $\kappa_{\mathrm{BE}} \le -1$).
3. **Depth-3 Quantum Krylov Collapse & Minimal Dimension $d=4$ (Theorems 4.2–4.3):** For any $B=B^*$ annihilating $V_2(\psi)$, $\langle\psi|\Gamma_2(A,B)|\psi\rangle = \frac{1}{2}\sum_{j,k}\langle [H_k,A]\psi, B[H_k,H_j^2]\psi\rangle$. An explicit $4\times 4$ pure-integer ergodic generator $(H_1,H_2)$ on $M_4(\mathbb{C})$ ($\lambda_1=(3-\sqrt{5})/2$) satisfies $\langle e_0|\Gamma(A+tB)|e_0\rangle = 2$, $\langle e_0|\Gamma_2(A+tB)|e_0\rangle = 11+t \to -\infty$, giving $\kappa_\theta^{\mathrm{cb}} = \kappa_\theta(\mathcal{L}\otimes\mathrm{id}_{M_2}) = -\infty$ for all $\theta\in\mathcal{C}_{\mathrm{lin}}$.
4. **Universal Spin-$j$ Sub-Laplacian Collapse ($d=2j+1\ge 5$, Theorem 5.1):** Every canonical 2-generator spin-$j$ sub-Laplacian $\mathcal{L}_{\mathrm{sub}}^{(d)}(X) = -[J_z,[J_z,X]] - [J_x,[J_x,X]]$ ($j\ge 2$) collapses to $\kappa_\theta^{\mathrm{cb}} = \kappa_\theta(\mathcal{L}_{\mathrm{sub}}^{(d)}\otimes\mathrm{id}_{M_2}) = -\infty$ at $|j-2\rangle$ with squared slope $36\,j(2j-1)(j-1)^2(2j-3)^2 > 0$.
5. **Non-Commutative $\mathfrak{su}(2)$ Berger-Sphere SOS Recovery (Theorem 6.1):** Restoring $-\varepsilon[J_y,[J_y,\cdot]]$ ($\varepsilon>0$) recovers $\kappa_\theta^{\mathrm{cb}}(\mathcal{L}_{\mathbf{w}}^{(d)}) \ge \min_{\mathrm{cyc}}\frac{w_a^2 w_b^2 - w_c^2(w_a-w_b)^2}{2 w_a w_b w_c}$ uniformly across all $d\ge 2$ and every symmetric Kubo–Ando mean $\theta$ (giving $\min(1-\frac{1}{2\varepsilon},\frac{1}{2\varepsilon})$ for $(1,1,\varepsilon)$ and $+\frac{1}{2}$ for the isotropic Casimir).
6. **Pointwise Finiteness of Unitary QMS (Theorem 7.1):** Every finite symmetric unitary QMS on $M_d(\mathbb{C})$ has identically vanishing depth-3 leak and strictly finite $\kappa_{\mathrm{BE}}(\mathcal{L}_S;\psi) > -\infty$ at every pure state $|\psi\rangle$.

## Reproducibility

### 1. Standalone Lean 4.36.0 Verification (21 audited theorems, zero dependencies, zero `sorry`)
```bash
cd lean
lean -DwarningAsError=true -o QuantumSubRiemannianCollapse.olean QuantumSubRiemannianCollapse.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
```

### 2. AST-Audited Zero-Float SymPy Verification
```bash
python python/verify_zero_float.py
```

### 3. Direct 80-Digit Daleckii–Krein Carlen–Maas Hessian Cross-Audit
```bash
python python/verify_cm_direct_m2.py
```

## Licenses

- Code & Lean 4 formalization: **MIT** (`LICENSE`)
- Manuscript (`paper.tex`, `paper.pdf`): **CC-BY-4.0**
- Metadata: **CC0-1.0**
