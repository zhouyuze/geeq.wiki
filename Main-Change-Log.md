## Commit ID 5e6f36f, aa14e37

**Jun 28, 2018**

**Detail**: 

Add print function for the result.

## Commit ID b378968

**Jun 19, 2018**

**Message**: Use a common, maximum correlation matrix for all clusters

**Detail**:

For saving space consideration, we use one correlation matrix for all clusters since they shares the same correlation, the size of which is the number of observations in the maximum clusters.

## Commit ID 5696c79

**Jun 19, 2018**

**Message**: add QIC

**Detail**:

QIC is a criteria for select correlation structure and variable.

Reference:
[QIC](http://links.jstor.org/sici?sici=0006-341X%28200103%2957%3A1%3C120%3AAICIGE%3E2.0.CO%3B2-Q)

## Commit ID f8520cd

**Jun 12, 2018**

**Message**: support m-dependent, unstructured correlation type

**Detail**:

Our GEE method now supports m-dependent and unstructured correlation type. For m-dependent, users must specify Mv argument, the number of alpha. For unstructured, the number of alpha is (n^2-n)/2, where n is the cluster size of maximum clusters.

## Commit ID 7ea44bc 

**May 30, 2018**

**Message**: Write family functions in C++

**Detail**:

We used family functions from R previously. For extension convenience, these functions are implement in C++ again and the user only need to pass a string which indicates the family type and link type.

[relevant file](https://github.com/zhouyuze/geeq/blob/7ea44bc93c3607ebbd136d9371933311318872e0/src/utils.cpp)

## Commit ID b9a7ea6

**May 27, 2018**

**Message**: split model and method

**Detail**:

GEE and QIF are different estimation method for the same model, so we extract the [model class](https://github.com/zhouyuze/geeq/blob/b9a7ea65cc17c6fe81d73485ef3386e42a5a5483/src/include/model.h). [GEE](https://github.com/zhouyuze/geeq/tree/b9a7ea65cc17c6fe81d73485ef3386e42a5a5483/src/include/gee.h) and [QIF](https://github.com/zhouyuze/geeq/tree/b9a7ea65cc17c6fe81d73485ef3386e42a5a5483/src/include/QIF.h) are derivative classes which contain key components (like hessian matrix, Q and etc) and functions for solving the model.

## Commit ID b1c8d73

**Message**: implements basic qif

**May 27, 2018**

**Detail**:

Using quadratic influence function to solve generalised estimating equations

[relevant file](https://github.com/zhouyuze/geeq/blob/b1c8d73963dcc2897793991b5c3571d3b7e56a1c/src/include/QIF_Para.h)

Reference:
[Improving generalised estimating equations using quadratic inference functions](http://www.jstor.org/stable/2673612)

## Commit ID 81ca445

**May 19, 2018**

**Message**: add gaussian pseudolikelihood and geodesic distance criteria

**Detail**:

* add sandwich variance for beta
* add gaussian pseudolikelihood criteria
* add geodesic distance criteria

Reference:
[sandwich](http://www.jstor.org/stable/2336267)
[criteria](https://onlinelibrary.wiley.com/doi/full/10.1002/sim.4300)

## Commit ID 199b12b

**May 19, 2018**

**Message**: put all things into GEE_Para class

**Detail**:

[relevant file](https://github.com/zhouyuze/geeq/blob/fb421158206bbd43f1b74df5cc4b99c26b78d411/src/include/gee.h)

Create three class: 

* GEE_Control: contains parameters to control the iterator process
* Penalty_Options: parameters about penalty
* GEE_Para: everything about the iterator process

GEE_Para's member variables can be divided into two part:

* The model itself: data, family object etc.
* Some intermediate result.

GEE_Para's member functions can also be divided into tow part:

* Update function in each iteration.
* Functions to access the result.

## Commit ID 41fedca

**May 15, 2018**

**Message**: Wrap C interface, do simple parameter check

**Detail**:

Writing a R function warping the C interface. In the R function, currently do the following things ([relevant file](https://github.com/zhouyuze/geeq/blob/41fedca06c7a3350fed39d3021bc4b3b4768c947/R/gee.R)):

1. Extract covariate, response and cluster size from data from.
2. Check the parameters about equation structure, including family functions and working correlation.
3. Initialize model parameters: beta, alpha and phi.

## Commit ID 318d3e6

**May 15, 2018**

**Message**: make code more efficient and use less memory

**Detail**:

1. For the correlation matrix, since subjects are uncorrelated between clusters, I use a vector of matrix for each cluster instead of putting all subject into a big matrix. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L133-L134))

2. For matrix product of diagonal matrix, multiply the diagonal by each row or column. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L83)) Since `.each_row()` is not a const function, I have to get rid of the `const` mark in the function definition.

3. Using `solve` instead of inverse matrix. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L112))
