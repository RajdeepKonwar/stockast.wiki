Welcome to the stockast wiki!

# Introduction
We are using a Black-Scholes stochastic model to forecast the behavior of the stock market by calculating the option pricing at various time intervals. Black-Scholes is the most widespread mathematical model used in financial markets, for pricing options on various assets such as equities, stock options and so on. Other numerous models (like the Heston model) can be formulated by modifying the assumptions of the Black-Scholes model. Black-Scholes is often criticized for its strict assumptions. This can be alleviated by pairing it up with Monte-Carlo simulations.

Performing Monte-Carlo not only provides a better approximation, but is also a practical method for forecasting stock prices. These samples can then be extended to calculating prices of various options such as the American or
the European call and put, Asian markets, etc. Black-Scholes model in itself is a continuous time-driven stochastic process but since computer simulations require discrete time processes, we are discretizing Black-Scholes by what is
known as Euler discretization.

The Black–Scholes model assumes that the market consists of at least one risky asset, usually called the stock, and one riskless asset, usually called the money market, cash, or bond. The rate of return on the riskless asset is
constant and thus called the risk-free interest rate.

# Methodology
Taking a recursive Euler discretization of the Black-Scholes equation, we can generate future values of stock prices depending on the number of time-steps. This introduces an issue: the equation depends completely on the pseudorandom number generator, whose output can be unpredictable, hence is not a good prediction of a real life market.

This is where Monte-Carlo method comes into play. We approximate the values for a large number of timesteps, to ensure we are getting the most optimally accurate price approximation to a real life market scenario. We call the recursive function “runBlackScholesModel” within the inner loop of the Monte-Carlo simulations in our code (100 inner and 10,000 outer loops
making a total of 1,000,000 iterations). This function returns a vector of 180 elements representing predicted stock prices for the next 180 mins (3 hrs).

At the outer loop, we take the average of 100 of these stock-price vectors into another vector called avgStock. Once the outer loops are completed, we take the average of 10,000 avgStock vectors into a single vector called optStock, containing the most optimal outcome from running the MonteCarlo simualtions a million times. The same execution is repeated with
50,000 outer loop iterations resulting in 5 million iterations (section 5).

Inside the “runBlackScholesModel” function, we generate an array of random numbers having standard normal distribution (with mean of 0.0 and standard deviation 1.0) based on a seed created by the system clock by making use of the available C++ class templates “default random engine” and “normal distribution”.

After completion of the Monte-Carlo simulations, we make use of an opensource library “gnuplot-iostream” in order to plot the most-optimal outcome of our code as a function of price vs time. Also a flag “plotFlag” is added to the code to set it from the terminal to either 0 (don’t plot) or 1 (plot). This helps in calling the program repeatedly from a shell script without having to plot each run (instrumental in running profiling tests).
