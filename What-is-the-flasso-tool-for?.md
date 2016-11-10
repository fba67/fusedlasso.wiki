Flasso tool provides a collection of graphics to facilitate the interpretation of results achieved via the fused lasso model.
Fused lasso is a model for associating temporal or spatial features of input variable to the response variable in a **robust fashion**. The fusedlasso function function is available in genlasso package \ref{}.

Unlike Lasso \ref{}, fused lasso is able to identify and keep correlated but informative features for predicting the response.

This function takes γ as one of its argument, which represents the ratio between coefficients of sparsity and fusion regularizers. Of course, to achieve the optimal value for this parameter, one needs to utilize parameter selection approaches, such as cross validation. In the flasso tool, we perform the cross validation task and retrieve the regression coefficients corresponding to the optimal parameters.

In addition, this tool is mainly developed to account for the downstream analyses, which includes various interpretation ways of the results.