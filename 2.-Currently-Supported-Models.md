# Current Models

The currently supported models deal with regression and classification. This page will list them.

## Regression Models Currently Supported (39):

| Package       | Algorithm          |
|---------------|--------------------|
| earth         | bag_mars           |
| bag_mars      | rpart              |
| rpart         | bag_tree           |
| dbarts        | bart               |
| bart          | boost_tree         |
| lightgbm      | boost_tree         |
| xgboost       | boost_tree         |
| Cubist        | cubist_rules       |
| partykit      | decision_tree      |
| rpart         | decision_tree      |
| mgcv          | gen_additive_mod   |
| brulee        | linear_reg         |
| gee           | linear_reg         |
| glm           | linear_reg         |
| glmer         | linear_reg         |
| glmnet        | linear_reg         |
| gls           | linear_reg         |
| lm            | linear_reg         |
| lme           | linear_reg         |
| lmer          | linear_reg         |
| stan          | linear_reg         |
| stan_glmer    | linear_reg         |
| earth         | mars               |
| brulee        | mlp                |
| nnet          | mlp                |
| kknn          | nearest_neighbor   |
| gee           | poisson_reg        |
| glm           | poisson_reg        |
| glmer         | poisson_reg        |
| glmnet        | poisson_reg        |
| hurdle        | poisson_reg        |
| stan          | poisson_reg        |
| stan_glmer    | poisson_reg        |
| zeroinfl      | poisson_reg        |
| randomForest  | rand_forest        |
| ranger        | rand_forest        |
| xrf           | rule_fit           |
| LiblineaR     | svm_linear         |
| kernlab       | svm_linear         |
| kernlab       | svm_poly           |
| kernlab       | svm_rbf            |

## Classification Models Currently Supported (31):

| Package          | Algorithm             |
|------------------|-----------------------|
| earth            | bag_mars              |
| bag_mars         | earth                 |
| discrim_flexible | dbarts                |
| bart             | MASS                  |
| discrim_linear   | mda                   |
| discrim_linear   | sda                   |
| discrim_linear   | sparsediscrim         |
| discrim_quad     | MASS                  |
| discrim_quad     | sparsediscrim         |
| discrim_regularized | klaR                |
| gen_additive_mod | mgcv                  |
| logistic_reg     | brulee                |
| logistic_reg     | gee                   |
| logistic_reg     | glm                   |
| logistic_reg     | glmer                 |
| logistic_reg     | glmnet                |
| logistic_reg     | LiblineaR             |
| mars             | earth                 |
| mlp              | brulee                |
| mlp              | nnet                  |
| multinom_reg     | brulee                |
| multinom_reg     | glmnet                |
| multinom_reg     | nnet                  |
| naive_Bayes      | klaR                  |
| nearest_neighbor | kknn                  |
| rule_fit         | xrf                   |
| svm_linear       | kernlab               |
| svm_linear       | LiblineaR             |
| svm_poly         | kernlab               |
| svm_rbf          | kernlab               |
| svm_rbf          | liquidSVM             |

