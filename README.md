# Monte-Carlo
Monte Carlo Code
import numpy as np

def monte_carlo_integral(f, a, b, n_samples=10000):
    """
    Estimate integral of f(x) from a to b using Monte Carlo method.
    
    Parameters:
    -----------
    f : callable
        Function to integrate.
    a, b : float
        Integration limits.
    n_samples : int
        Number of random samples.
    
    Returns:
    --------
    float : estimated integral
    """
    x = np.random.uniform(a, b, n_samples)
    y = f(x)
    return (b - a) * np.mean(y)
