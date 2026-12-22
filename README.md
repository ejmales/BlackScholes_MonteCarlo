# Monte Carlo Option Pricer

Prices European call options with both the Black-Scholes formula and a Monte Carlo simulation.

The Monte Carlo pricer simulates the stock's price at expiry using geometric Brownian motion, averages the discounted payoffs, and reports a standard error. The project shows the estimate converging to the Black-Scholes value, with the error falling like 1/√N, and uses a real stock's price, strike and implied volatility from the S&P 500 as inputs. The Black-Scholes model assumes constant volatility, log-normal prices, and no dividends paid out. In reality, the market does not work this way. Volatility isn't constant, 'fat tails' are much more common than predicted, and trading isn't frictionless.
 
**Using:** Python, NumPy, SciPy, Matplotlib, yfinance
## Main code
MonteCarlo.ipynb is the simplest, original version. It starts by using the Black-Scholes closed form formula with user-input values for Spot Price ('\$'), Strike Price ('\$'), Risk-free Interest rate, Time until expiry (years), Volatility to calculate an appropriate call option price. \
<img src="bsmeq.png" width="400"> \
It then takes the same inputs as before, as well as an N value (number of simulated paths), for the Monte-Carlo simulation, which then converges onto the Black-Scholes price as shown below.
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
    <td align="center">
      <img src="standarderror.png" width="400"><br>
      <em>Graph showing the 1/√N nature of the Monte-Carlo standard error</em>
    </td>
  </tr>
</table>

MC_paths.ipynb makes the second image above. same code.
## Antithetic variables
MC_antithetic.ipynb uses antithetic variates (-Z as well as Z) to reduce the amount of error. 
``` bash
ST1=S*np.exp(t*(r-(sig**2)*0.5)+sig*(t**0.5)*Z)
ST2=S*np.exp(t*(r-(sig**2)*0.5)+sig*(t**0.5)*-Z) #monte carlo eq based off geometric brownian motion
C_1=np.exp(-r*t) * (np.maximum(ST1-K,0))
C_2=np.exp(-r*t) * (np.maximum(ST2-K,0))
C=(C_1+C_2)/2
    
running_mean = ((np.cumsum(C_1)/n)+(np.cumsum(C_2)/n))/2
running_err = np.sqrt((np.cumsum(C**2)/(n**2) - (running_mean**2)/n))
```

For these inputs that I ran:
``` bash
def mc_call(S,K,r,t,sig,N)
...
mc_call(100,105,0.05,1,0.2,100000)
```
The error from the original code averaged around 0.042, whereas when using antithetic variates, it averaged around 0.023. This is important, as the error with the Monte-Carlo simulation falls like 1/√N, which means that 10x as many simulations are required for just an extra decimal point of precision. Therefore, any reduction to the error is useful.\
<img src="mcantithetic.png" width="400"> \

## Using real market data

Finally, MC_market.ipynb takes inputs of Expiration date, Risk-free Interest rate, and N (number of simulated paths), and indexes the S&P 500 call options for that expiration date, using yfinance. The code then calculates an option price as before.
<table>
  <tr>
    <td align="center">
      <img src="datareal.png" width="400"><br>
      <em>Code run with real market data</em>
    </td>
    <td align="center">
      <img src="dataerror.png" width="400"><br>
      <em></em>
    </td>
  </tr>
</table>

## Requirements

- Python 3.14+
- NumPy
- SciPy
- yfinance
- matplotlib
- pandas

## Limitations and ideas for future work

- Work on American and Asian type options, as the code currently works only for European style.
- Put-Call parity check
- The Greeks
- Implied volatility solver
