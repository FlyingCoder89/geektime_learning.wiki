**Machine Learning:** the study of computer algorithms that improve automatically through experience and by the use of data [-by Wikipedia's Definition]

**Note: This post is mainly based on python library Scikit-Learn**

Applications:
> * Email Spam Detection
> * Adverse Event Prediction in Healthcare
> * Image Classification and Object Recognition (More on [Deep Learning](https://github.com/dwu12/rice-learn/wiki/Deep-Learning))
> * Game Playing Agents
> * Speech Processing
> * autonomous vehicles
> * Trajectory tracking
> * Predicting the future
> * Natural text understanding

Relations between Machine Learning and Statistics:
> Many machine learning methods are developed in statistics. However, statistics emphasis more on models and formal methods to estimate parameters and quantify uncertainty. While machine learning emphasis on algorithms and minimize loss

4 Types of Statistical Learning: 
> <img width="596" alt="image" src="https://user-images.githubusercontent.com/19599458/159750394-7d840caa-3417-4ee9-aedb-da657ff5b680.png">

Two types of model: 
> 1. Generative model p(y,x): ‌Naïve Bayes, Markov random fields , Hidden Markov Models (HMM)
> 2. Discriminative modle p(y|x): ‌Logistic regression , Scalar Vector Machine, Traditional neural networks‌ , Nearest neighbour , Conditional Random Fields (CRF)s

# Supervised Learning

**Supervised Learning** is to learn a function given a set of (input, output) examples, The key assumption is that we have access to true outputs (target value / labels)

## Linear Regression

**Linear Regression:** Use Ordinary Least Square (OLS) method to estimate the unknown parameters in a linear regression model

Linear Regression usually has the following form: 

<img width="134" alt="image" src="https://user-images.githubusercontent.com/19599458/159810738-14f0e168-c180-49fc-b18b-99ed603dcb79.png">

Where the predict value has the form: 
<img width="72" alt="image" src="https://user-images.githubusercontent.com/19599458/159811208-a4d46fc0-2ca7-4768-8899-1577fdeef080.png">

Under OSL method, we have have a estimate value of parameter as: 

<img width="200" alt="image" src="https://user-images.githubusercontent.com/19599458/159811337-8a82ef50-323e-4176-bdb4-e8e61f57345a.png">

Here is the code for scikit-learn: 

```
from sklearn.linear_model import LinearRegression
X = # define your X here
y = # define your y here
reg = LinearRegression().fit(X, y)
reg.score(X, y) # The coefficient of determination R^2

reg.predict(new_x) # define your new_x here, usually be validation_x or test_x
```
Another important topic for linear regression is bias-variance tradeoff
> * Linear machine learning algorithms (simple model) often have a high bias but a low variance.
> * Nonlinear machine learning algorithms (complex model) often have a low bias but a high variance.

![image](https://user-images.githubusercontent.com/19599458/159817663-acda763d-bbc8-4962-b875-ef20e6291a5c.png)


## Logistic Regression

**Logistic regression** is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. - [Logistic Regression Wikipedia](https://en.wikipedia.org/wiki/Logistic_regression#:~:text=Logistic%20regression%20is%20a%20statistical,a%20form%20of%20binary%20regression).

Then essence of logistic regression is the combination of linear regression with a link function (sigmoid function), think about why we need logistic regression: In linear regression, we know that our target value is continuous and not bounded, what if we our target value is discrete value with a [0,1] distribution? Two way to alter linear regression:
> * redefine x to make y in range(0,1)
> * apply some function to y to make it in range(0,1), obviously this is easy to apply. That function is called a link function (usually be sigmoid function)

Let's first take a look at sigmoid function: 

<img width="310" alt="image" src="https://user-images.githubusercontent.com/19599458/159813265-62ae739b-b82d-4467-a8bb-0a33d9ed464c.png">

It has a nice property to bound the data between [0,1]

![image](https://user-images.githubusercontent.com/19599458/159813333-c061af16-0883-4b07-97cc-0f9bf9e1c7c4.png)

By replacing x as 
<img width="61" alt="image" src="https://user-images.githubusercontent.com/19599458/159813490-f3bd6730-3c34-4490-b0c4-b4b03b9dc8b5.png">
, we have

<img width="232" alt="image" src="https://user-images.githubusercontent.com/19599458/159813431-f695b4b9-4a09-4cce-a9b5-1d93bdf4480e.png">

**Logistic Regression can also deal with multiclass case.**
> 1. Use one-vs-rest scheme (this can be treated as a binary classification)
> 2. Use cross-entropy loss for multi-class

Unlike linear regression, logistic regression doesn't have a closed form to solve parameters. Instead, we need local search algorithm like newton method: here f(x) is the cost function of the model

<img width="201" alt="image" src="https://user-images.githubusercontent.com/19599458/159815539-6e8a2b0c-5e78-4a51-a547-b711b433d8f2.png">

Sometimes we also need to consider regularization. Regularization refers to techniques that are used to calibrate machine learning models in order to minimize the adjusted loss function and prevent overfitting or under-fitting. here are 4 regularization: 

<img width="495" alt="image" src="https://user-images.githubusercontent.com/19599458/159817183-e73f5070-6d79-403a-a273-7c8a080237a7.png">


Scikit-Learn Code for Logistic Regression

```
from sklearn.linear_model import LogisticRegression
X = # define your X here
y = # define your y here
clf = LogisticRegression(random_state=0).fit(X, y)
clf.predict(new_x) # define your new_x here, could be either validation_x and test_x
clf.score(X, y) # mean accuracy on the given test data and labels.
```
## LDA / QDA
**Linear Discriminant Analysis(LDA)**: A classifier with a **linear decision boundary**, generated by fitting class conditional densities to the data and using Bayes’ rule - [[scikit-learn LDA](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.LinearDiscriminantAnalysis.html#sklearn.discriminant_analysis.LinearDiscriminantAnalysis)]

**Quadratic Discriminant Analysis(QDA)**: A classifier with a **quadratic decision boundary**, generated by fitting class conditional densities to the data and using Bayes’ rule - [[scikit-learn QDA](https://scikit-learn.org/stable/modules/generated/sklearn.discriminant_analysis.QuadraticDiscriminantAnalysis.html#sklearn.discriminant_analysis.QuadraticDiscriminantAnalysis)]

LDA and QDA algorithm is based on Bayes theorem and classification of an observation is done in following two steps. [by [Prashant Shekhar](https://datascienceplus.com/how-to-perform-logistic-regression-lda-qda-in-r/#:~:text=LDA%20(Linear%20Discriminant%20Analysis)%20is,for%20all%20class%20is%20normal.)]
> 1. Identify the distribution for input X for each of the class (or groups ex Y=k1, k2, k3 etc )
> 2. Flip the distribution using Bayes theorem to calculate the probability Pr(Y=k|X=x)

sklearn code:

```
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.discriminant_analysis import QuadraticDiscriminantAnalysis
X = # define your X 
Y = # define your Y

# choose one (use linear boundary or quadratic boundary)
clf = LinearDiscriminantAnalysis()
clf = QuadraticDiscriminantAnalysis()
#
clf.fit(X, y)
clf.predict(new_x)
```

## Support Vector Machine

**Support vector machine (SVM)** is a supervised learning method for classification, regression and outliers detection. (Usually use for classification problem)

The advantages of SVM are [[scikit-Learn SVM](https://scikit-learn.org/stable/modules/svm.html)]:
> * Effective in high dimensional spaces.
> * Still effective in cases where number of dimensions is greater than the number of samples.
> * Uses a subset of training points in the decision function (called support vectors), so it is also memory efficient.
> * Versatile: different Kernel functions can be specified for the decision function. Common kernels are provided, but it is also possible to specify custom kernels.

The Disadvantages of SVM are [[scikit-Learn SVM](https://scikit-learn.org/stable/modules/svm.html)]:
> * If the number of features is much greater than the number of samples, avoid over-fitting in choosing Kernel functions and regularization term is crucial.
> * SVMs do not directly provide probability estimates, these are calculated using an expensive five-fold cross-validation (see Scores and probabilities, below).

**The fundamental idea of SVM:**

Image for a classification problem, we can easily find infinite lines that separate the data successfully. But which one should we consider the best classification?
<img width="337" alt="image" src="https://user-images.githubusercontent.com/19599458/159833835-2e0546d4-da84-4ef3-af08-789e13e7e6a4.png">

Try to think about in two questions: 
> 1. What if there is a point far away from the boundary and on the wrong side?
> 2. What if there is a point on the right side of the boundary, but very close to it?

**We need a classifier that maximize the distance between nearest data point!**

<img width="360" alt="image" src="https://user-images.githubusercontent.com/19599458/159837083-5d53eef8-1b30-4c5a-a03d-71fbc0c533e8.png">

In above plot, we see that line C has the maximum margin, thus C is the best line (hyperplane) to choose

<img width="373" alt="image" src="https://user-images.githubusercontent.com/19599458/159837976-847adc8f-3c7c-4f33-be86-5874d0cc2c5a.png">

In above plot, Although B seems to have the larger margin than A, however, we still choose A. Since in SVM, the accuracy is prior to margin maximization. We don't need to consider outliers that make the separation impossible since SVM has a feature to ignore outliers which makes it robust. 

Consider what if there is no outlier and the data still seems non-separable?

<img width="347" alt="image" src="https://user-images.githubusercontent.com/19599458/159838652-e1dd2bcb-264a-4def-90a4-052d92259f05.png">

We can solve this by creating a new axis z = x^2 + y^2 

<img width="353" alt="image" src="https://user-images.githubusercontent.com/19599458/159838771-df3ccd8d-81c0-4730-b8fd-40c7e1d2450c.png">

This is called kernel trick. SVM kernel is a function that takes low dimensional input space and transforms it to a higher dimensional space i.e. it converts not separable problem to separable problem [[by sunil](https://www.analyticsvidhya.com/blog/2017/09/understaing-support-vector-machine-example-code/#h2_5)]

Kernel functions:
> 1. Linear
> 2. Polynomial
> 3. rbf
> 4. sigmoid tanh

Sklearn code: 

```
from sklearn import svm
X = #
y = #
clf = svm.SVC()
clf.fit(X,y)
clf.predict(new_X)
```

## Naive Bayes

**Naive Bayes** assumes that all features are independent. 

<img width="285" alt="image" src="https://user-images.githubusercontent.com/19599458/159824786-235850ff-8cd5-4a17-8e0a-17be155f8191.png">

Thus we have 

<img width="408" alt="image" src="https://user-images.githubusercontent.com/19599458/159824859-8bfcf475-7f9c-42f9-b641-b5fe01245b75.png">

Common assumptions for Naive Bayes:
> 1. Gaussian Naive Bayes: The likelihood of the features is assumed to be Gaussian
> 2. Multinomial Naive Bayes: Multinomially distributed data, and is one of the two classic naive Bayes variants used in text classification
> 3. Complement Naive Bayes: an adaptation of the standard multinomial naive Bayes (MNB) algorithm that is particularly suited for **imbalanced data sets**
> 4. Bernoulli Navie Bayes: for data that is distributed according to multivariate Bernoulli distributions
> 5. Categorical Navie Bayes: for categorically distributed data. It assumes that each feature, which is described by the index i, has its own categorical distribution

Sklearn code: 

```
from sklearn.naive_bayes import GaussianNB
X = # define your X 
Y = # define your Y
gnb = GaussianNB()
y_pred = gnb.fit(X, Y).predict(X_test)
```

## Decision Tree
**Decision Tree:** a non-parametric supervised learning method used for classification and regression, also called Classification and Regression Trees(CART). The goal is to create a model that predicts the value of a target variable by learning simple decision rules inferred from the data features. A tree can be seen as a piecewise constant approximation by definition of [scikit-learn decision tree](https://scikit-learn.org/stable/modules/tree.html#tree-algorithms-id3-c4-5-c5-0-and-cart)

Usually input X = (x1,x2,...xk) is binary (values are 0,1) and output Y is also binary

Here is a simple example of Decision Tree:

<img width="257" alt="image" src="https://user-images.githubusercontent.com/19599458/159761258-251747a7-e179-4111-a7f0-1104820aec7d.png">

Advantages of decision tree (from [scikit-learn decision tree](https://scikit-learn.org/stable/modules/tree.html#tree-algorithms-id3-c4-5-c5-0-and-cart)):
> * Simple to understand and to interpret, trees can be visualized 
> * Don't need data normalization; create dummy variable and remove blank values (**Note scikit-learn doesn't support missing values for now**
> * The cost of using the tree (i.e., predicting data) is logarithmic in the number of data points used to train the tree.
> * Able to handle both numerical and categorical data. **(Note scikit-learn implementation does not support categorical variables for now)** 
> * Able to handle multi-output problems.
> * Uses a white box model. If a given situation is observable in a model, the explanation for the condition is easily explained by boolean logic. By contrast, in a black box model (e.g., in an artificial neural network), results may be more difficult to interpret.
> * Possible to validate a model using statistical tests. That makes it possible to account for the reliability of the model.
> * Performs well even if its assumptions are somewhat violated by the true model from which the data were generated.

disadvantages of decision tree (from [scikit-learn decision tree](https://scikit-learn.org/stable/modules/tree.html#tree-algorithms-id3-c4-5-c5-0-and-cart)):
> * Decision-tree learners can create over-complex trees that do not generalize the data well. This is called overfitting. Mechanisms such as pruning, setting the minimum number of samples required at a leaf node or setting the maximum depth of the tree are necessary to avoid this problem.
> * Decision trees can be unstable because small variations in the data might result in a completely different tree being generated. This problem is mitigated by using decision trees within an ensemble.
> * Predictions of decision trees are neither smooth nor continuous, but piecewise constant approximations as seen in the above figure. Therefore, they are not good at extrapolation.
> * The problem of learning an optimal decision tree is known to be NP-complete under several aspects of optimality and even for simple concepts. Consequently, practical decision-tree learning algorithms are based on heuristic algorithms such as the greedy algorithm where locally optimal decisions are made at each node. Such algorithms cannot guarantee to return the globally optimal decision tree. This can be mitigated by training multiple trees in an ensemble learner, where the features and samples are randomly sampled with replacement.
> * There are concepts that are hard to learn because decision trees do not express them easily, such as XOR, parity or multiplexer problems. **(Algorithm like KNN, SVM and Gaussian Model is good at those) **
> * Decision tree learners create biased trees if some classes dominate. It is therefore recommended to balance the dataset prior to fitting with the decision tree.

Basic Python Code: 

```
from sklearn import tree
X = # define your X 
Y = # define your Y

## choose one 
clf = tree.DecisionTreeClassifier() # For classification
clf = tree.DecisionTreeRegressor() # For regression
##

clf = clf.fit(X,Y)   
clf.predict(new_X) # You need to define new_X, usually use Validation X to validate your model, and Test X to text your finalized model

import graphviz # you can see the graph of your current tree (don't use if your model (tree) is large)
dot_data = tree.export_graphviz(clf, out_file=None) 
graph = graphviz.Source(dot_data) 
graph.render("Your Tree Name")
```

When your decision tree has a large number of features (in high dimensional space), it is very likely to overfit.

How to avoid overfitting for decision tree:
> * Perform dimensionality reduction (PCA, ICA or Feature Selection) before create a tree
> * Prune leaf with:
> > * max_depth (start with 3), usually works well on high dimensional features
> > * min_sample_leaf (start with 5), if leaf node sample has high variance, we can choose to use float (usually = 1 is the best choice) 

Some criteria we can choose: 
> For Classification
> > * Gini
> > * Entropy
> > * Misclassification

Compare to Gini, Entropy is more sensitive to impurity. Therefore, in higher dimensionality or large noisy data, Entropy is easy to overfit. In reality, both of them perform quite equal. Where Entropy is slow compare to Gini since Gini doesn't need to calculate log-algorithm. 

<img width="800" alt="image" src="https://user-images.githubusercontent.com/19599458/159768155-00134b6d-bc97-45ed-a94c-867695d2d00a.png">

> For Regression 
> > * Mean Squared Error
> > * Mean Absolute Error 

## Ensemble Learning

**Ensemble Methods** aim to combine multiple predictors to achieve better performance than each individual predictor could on its own.

Three types of this idea: 
> 1. Bootstrap aggregating (bagging): improving predictions in high variance, low bias datasets
> 2. Boosting: combining "weak" learners into a "strong" learner
> 3. Super Learner: Using cross-validation to create a combined learner that does as well as the best learner in ensemble

![image](https://user-images.githubusercontent.com/19599458/160217986-bba290d7-2a9a-4ce5-b9bd-6c7fd473493d.png)


**Bagging:** In averaging methods, the driving principle is to build several estimators independently and then to average their predictions. On average, the combined estimator is usually better than any of the single base estimator because its variance is reduced [[scikit-learn ensemble method](https://scikit-learn.org/stable/modules/ensemble.html#voting-classifier)]

> ### Random Forest
> **Random Forest:** A popular ensemble method is to combine multiple decision trees (typically via bagging, but other methods also exist), leading to a random forest family of models. Algorithm is blow:

> <img width="568" alt="image" src="https://user-images.githubusercontent.com/19599458/160216416-ccb189e2-324e-4dbf-8d62-29c567b9a4e9.png">

> There are many different types of trees:
> > For example : Bayesian auto-regressive trees (BART) use Gibbs sampling to generate posterior samples (sample one tree out of 200 given the others are fixed). Prior favors "small" trees.

```
from sklearn.ensemble import RandomForestClassifier
X = #
Y = #
clf = RandomForestClassifier()
clf = clf.fit(X, Y)
```

**Boosting:** In boosting methods, base estimators are built sequentially and one tries to reduce the bias of the combined estimator. The motivation is to combine several weak models to produce a powerful ensemble. [[scikit-learn ensemble method](https://scikit-learn.org/stable/modules/ensemble.html#voting-classifier)]

Algorithm: 
> Step 1: The base algorithm reads the data and assigns equal weight to each sample observation.
> Step 2: False predictions made by the base learner are identified. In the next iteration, these false predictions are assigned to the next base learner with a higher weightage on these incorrect predictions.
> Step 3: Repeat step 2 until the algorithm can correctly classify the output.

### AdaBoost

Algorithm:
> 1. Initialize the dataset and assign equal weight to each of the data point.
> 2. Provide this as input to the model and identify the wrongly classified data points.
> 3. Increase the weight of the wrongly classified data points.
> 4. go to (2) until satisfied

### Gra

### XGBoost
### CatBoost

### Super-Learner

<img width="569" alt="image" src="https://user-images.githubusercontent.com/19599458/160216868-ae2ebc27-9c6e-4f26-b43b-14aa188cfe5f.png">

<img width="800" alt="image" src="https://user-images.githubusercontent.com/19599458/160216938-add0dc5c-8536-40a9-baf0-e349f9e56e83.png">


## K-Nearest Neighbor 
## Neural Network 
# Unsupervised Learning
## K-Means
## PCA
# Semi-Supervised Learning
# Reinforcement Learning
# Basic workflow
# Other Machine Learning 