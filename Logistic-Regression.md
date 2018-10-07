# Logistic Regression

### Linear vs. Logistic Regression
1. Linear Regression ~ continuous prediction
2. Logistic Regression ~ Discrete Prediction

## Types of Logistic Regressions
1. Binary (Pass/Fail)
2. Multi-class (dog, cat, mice)
3. Ordinal (Low, Medium, High)

### Sigmoid Activation Function
- maps predicted values to probabilities between 0 and 1
- Sigmoid Function: 

![f1]

![](https://ml-cheatsheet.readthedocs.io/en/latest/_images/sigmoid.png)


### Cost Function
- Cannot use MSE function, since predictions are now non-linear due to Sigmoid activation
- Must now use Cross-Entropy loss

![](https://ml-cheatsheet.readthedocs.io/en/latest/_images/ng_cost_function_logistic.png)

![](https://ml-cheatsheet.readthedocs.io/en/latest/_images/logistic_cost_function_joined.png)

- Benefit of using Cross-Entropy Loss (Log-Loss)
1. smooth monotonic function makes it easy to calculate gradient and minimize cost
2. penalizes confidently wrong predictions more than it rewards confidently correct predictions




[f1]: http://chart.apis.google.com/chart?cht=tx&chl=S(z)=\frac{1}{1%2Be^{-z}}