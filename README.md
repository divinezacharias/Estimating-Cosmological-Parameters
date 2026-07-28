The large-scale structure of the universe encodes information about its composition, expansion
history, and initial conditions [4]. The matter power spectrum, P(k), describes how matter density
fluctuations vary with scale and is one of the central tools in modern cosmology [1, 4]. Its shape and
amplitude are sensitive to the Hubble constant (H0), the matter density (Ωm), the spectral index
(ns), and the primordial amplitude (As). Accurate inference of these parameters helps constrain
ΛCDM.

The goal of this project is to use BayesFlow to infer the posterior distribution over θ = {H0, Ωm, ns, As}
given a noisy observation of the linear matter power spectrum P(k) at redshift z = 0, where k
is the wavenumber. You will build an amortized neural posterior estimator (NPE) with jointly
trained summary and posterior networks, then assess its calibration on simulated test data.
