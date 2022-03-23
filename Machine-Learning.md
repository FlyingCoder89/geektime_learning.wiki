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

# Supervised Learning

**Supervised Learning**is to learn a function given a set of (input, output) examples, The key assumption is that we have access to true outputs (target value / labels)

## Linear Regression
## Logistic Regression
## Support Vector Machine
## Naive Bayes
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
## Random Forest
## Super-Learner
## K-Nearest Neighbor 
## Neural Network 
# Unsupervised Learning
## K-Means
## PCA
# Semi-Supervised Learning
# Reinforcement Learning
# Basic workflow
# Other Machine Learning 