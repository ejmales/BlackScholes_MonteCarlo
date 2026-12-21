# Monte Carlo Option Pricer

Prices European call options with both the Black-Scholes formula and a Monte Carlo simulation.

The Monte Carlo pricer simulates the stock's price at expiry using geometric Brownian motion, averages the discounted payoffs, and reports a standard error. The project shows the estimate converging to the Black-Scholes value, with the error falling like 1/√N, and uses a real stock's price, strike and implied volatility from the S&P 500 as inputs.

**Using:** Python, NumPy, SciPy, Matplotlib, yfinance

bsm.ipynb is the simplest, original version. It starts by using the Black-Scholes closed form formula with user-input values for Spot Price ('\$'), Strike Price ('\$'), Risk-free Interest rate, Time until expiry (years), Volatility to calculate an appropriate call option price. \
<img src="bsmeq.png" width="400"> \
It then takes the same inputs as before, as well as an N value (number of simulated paths), for the Monte-Carlo simulation, which then converges onto the Black-Scholes price as shown below.\
<table>
  <tr>
    <td align="center">
      <img src="mcconverge.png" width="400"><br>
      <em>The Monte-Carlo running mean converging on the Black-Scholes price</em>
    </td>
    <td align="center">
      <img src="mcmany.png" width="400"><br>
      <em>Several runs of the Monte-Carlo simulation, all converging</em>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center">
      <img src="veilnebulablue.png" width="400"><br>
      <em>Veil Nebula, DSS-2-blue</em>
    </td>
    <td align="center">
      <img src="veilnebulared.png" width="400"><br>
      <em>Veil Nebula, DSS-2-red</em>
    </td>
    <td align="center">
      <img src="veilnebulair.png" width="400"><br>
      <em>Veil Nebula, DSS-2-infrared</em>
    </td>
  </tr>
</table>

## What it does

- Takes a FITS file for any set of coordinates
- Reads the image data with Astropy
- Renders an image with Matplotlib

## Filters
| Filter | Wavelength (nm) | 
|--------|------------|
| DSS-2-red | 640-658 |
| DSS-2-blue | around 450 |
| DSS-2-infrared | 700-900 |

## Why

JWST and other telescopes observe the same object in many wavelength filters, and each filter shows different physics: infrared light passes through dust that blocks visible light, while blue light highlights hot young stars. Seeing the filters side by side makes that difference visible, rather than just something described in a textbook.

## Requirements

- Python 3.14+
- AstroPy
- Matplotlib

## Limitations and ideas for future work

- Does not yet retrieve the fits file from a survey itself, the file must be saved by the user.
- Images are displayed in greyscale, not combined into a colour composite.
- Could combine three filters into an RGB composite image?

## Acknowledgements

Images from the Digitized Sky Survey, retrieved from the ESO archive.
