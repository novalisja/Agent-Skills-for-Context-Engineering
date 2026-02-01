# L2 Hessian Multi-Scale Sheetness Filter for Fault Enhancement (3D Post-Stack)

This guide outlines a practical, step-by-step workflow to implement an **L2 Hessian-based multi-scale sheetness filter** for enhancing fault surfaces in a 3D post-stack seismic cube. The method uses the 3D Hessian of a Gaussian-smoothed volume, eigen-decomposition to classify local geometry, and an L2 (Frobenius) norm term to suppress random noise while amplifying planar discontinuities typical of faults.

## 1. Preprocessing (noise suppression + amplitude conditioning)

1. **Amplitude balancing:** Apply trace-wise RMS or AGC (short window) to stabilize amplitude variations before computing derivatives.
2. **Denoising (optional but recommended):**
   - Light **Gaussian smoothing** (σ ≈ 0.5–1.0 samples) or **structure-oriented filtering** to reduce incoherent noise while preserving discontinuities.
3. **Normalize** the volume (e.g., zero mean, unit variance) to stabilize parameter choices across datasets.

## 2. Compute the 3D Hessian via Gaussian derivatives

For each scale σ (in samples), compute second derivatives of a **Gaussian-smoothed** cube:

- The 3D Hessian at scale σ is:

\[
H(\sigma) =
\begin{bmatrix}
I_{xx}(\sigma) & I_{xy}(\sigma) & I_{xz}(\sigma) \\
I_{xy}(\sigma) & I_{yy}(\sigma) & I_{yz}(\sigma) \\
I_{xz}(\sigma) & I_{yz}(\sigma) & I_{zz}(\sigma)
\end{bmatrix}
\]

- Each second derivative is computed as a **Gaussian derivative**:

\[
I_{xx}(\sigma) = \sigma^2 \; (I * \partial^2 G_{\sigma} / \partial x^2)
\]

where \(G_{\sigma}\) is a 3D Gaussian kernel and \(\sigma^2\) provides scale normalization for second derivatives.

**Implementation tip:** Use **separable convolution** (1D kernels along each axis) to compute each second derivative efficiently.

## 3. Eigen-decomposition and ordering

For each voxel, compute eigenvalues \(\lambda_1, \lambda_2, \lambda_3\) of the Hessian, ordered by magnitude:

\[
|\lambda_1| \le |\lambda_2| \le |\lambda_3|
\]

For sheet-like structures (fault surfaces):
- \(|\lambda_1|\) is small (little curvature normal to the sheet).
- \(|\lambda_2|, |\lambda_3|\) are large (strong curvature in the sheet plane).

**Polarity handling:** If faults appear as discontinuities with negative curvature, enforce a sign constraint (e.g., require \(\lambda_2, \lambda_3 < 0\)). Otherwise, use absolute values.

## 4. L2 sheetness response per scale

Define the **Frobenius norm** of the Hessian eigenvalues:

\[
\|\Lambda\|_2 = \sqrt{\lambda_1^2 + \lambda_2^2 + \lambda_3^2}
\]

Then compute an L2 sheetness score (one example formulation):

\[
S_{\text{sheet}}(\sigma) = \exp\left(-\frac{\lambda_1^2}{2\beta^2}\right)
\cdot
\left(1 - \exp\left(-\frac{\lambda_2^2 + \lambda_3^2}{2c^2}\right)\right)
\cdot
\left(1 - \exp\left(-\frac{\|\Lambda\|_2^2}{2\gamma^2}\right)\right)
\]

Where:
- \(\beta\) suppresses non-sheet structures when \(|\lambda_1|\) is large.
- \(c\) controls response to strong sheet curvature (\(|\lambda_2|, |\lambda_3|\)).
- \(\gamma\) suppresses weak, noise-driven responses via the L2 norm.

**Typical defaults:** \(\beta = 0.5\), \(c = 0.5\), \(\gamma = 0.5\) (scaled to normalized data). Adjust if amplitudes are not standardized.

## 5. Multi-scale aggregation

Repeat steps 2–4 across **multiple scales** \(\sigma_1, \dots, \sigma_N\). Then aggregate:

- **Max response** (most common):
  \[
  S_{\text{multi}} = \max_{\sigma} S_{\text{sheet}}(\sigma)
  \]
- Optionally store \(\sigma\) of the max response to estimate fault thickness.

## 6. Output fault-enhancement volume

The final enhanced fault volume is \(S_{\text{multi}}\). You can optionally:
- Apply **nonlinear contrast stretching** (e.g., percentile-based clip 1–99%).
- Combine with coherence/semblance to suppress stratigraphic trends.

---

# Practical Tips

## Stability & Noise Suppression
- **Structure-oriented filtering** before Hessian computation reduces noise without blurring faults.
- Use **scale-normalized derivatives** (multiply by \(\sigma^2\)).
- Avoid too-large σ when faults are thin—over-smoothing suppresses discontinuities.

## Edge Handling
- Use **reflect or mirror padding** to avoid boundary artifacts in derivative computation.
- If chunking volumes, **pad overlap by ~3σ** to prevent edge loss.

## Parameter Defaults (good starting point)
- **σ range:** 1–6 samples (vertical) and 1–4 samples (inline/crossline).
- **Scale count:** 4–6, log-spaced (e.g., 1.0, 1.6, 2.5, 4.0, 6.0).
- **Thresholds:**
  - Reject response if \(|\lambda_2| < \epsilon\) or \(|\lambda_3| < \epsilon\) (e.g., \(\epsilon = 10^{-4}\)).
  - If polarity is known, require \(\lambda_2, \lambda_3\) to share sign.

## Performance Optimizations
- **Separable Gaussian derivatives** reduce 3D convolution cost from \(O(n^3)\) to \(O(3n)\) per axis.
- **Precompute kernels** per σ.
- **Block processing** with overlap (3–4σ) enables out-of-core processing.
- Use **multi-threading / GPU** (FFT-based or separable convolution) for large cubes.
- Cache **second derivatives** per scale if reusing for multiple attributes.

---

# Minimal Workflow Summary

1. Normalize input volume and apply light denoising.
2. For each scale σ:
   1. Compute Gaussian second derivatives and Hessian.
   2. Eigen-decompose, order eigenvalues.
   3. Compute L2 sheetness response.
3. Aggregate responses across scales with max operation.
4. Output the fault-enhancement volume.
