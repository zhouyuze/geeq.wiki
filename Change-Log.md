## Commit ID 41fedca

**Message**: Wrap C interface, do simple parameter check

**Detail**:

Writing a R function warping the C interface. In the R function, currently do the following things ([relevant file](https://github.com/zhouyuze/geeq/blob/41fedca06c7a3350fed39d3021bc4b3b4768c947/R/gee.R)):

1. Extract covariate, response and cluster size from data from.
2. Check the parameters about equation structure, including family functions and working correlation.
3. Initialize model parameters: beta, alpha and phi.

## Commit ID 318d3e6

**Message**: make code more efficient and use less memory

**Detail**:

1. For the correlation matrix, since subjects are uncorrelated between clusters, I use a vector of matrix for each cluster instead of putting all subject into a big matrix. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L133-L134))

2. For matrix product of diagonal matrix, multiply the diagonal by each row or column. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L83)) Since `.each_row()` is not a const function, I have to get rid of the `const` mark in the function definition.

3. Using `solve` instead of inverse matrix. ([relevant code](https://github.com/zhouyuze/geeq/blob/318d3e62941bdf38785d056488c45292f1a15aa6/src/gee.cpp#L112))
