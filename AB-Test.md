# A/B Test

What is a A/B Test?
> * A test that use to test a new set of features
> * Usually two group of people 
> > * control / base group : usually stands for exist version
> > * experiment group : usually stands for new version
> * Determine how user response differently in order to know which version is better

Where does A/B Test use for? 
> * different views / UI

**A/B Test is used for comparison, but A/B Test cannot tell you if something is missing**

Complements with A/B Test:
> 1. Analyse log data
> 2. User experience research to focus group
> 3. survey, human evaluation

History of A/B Test: Used for agriculture that compared different approaches to crops growth.

**Essence of A/B Test: Hypothesis Testing**

## Metric Choosing

Image we are in a e-commerce website that has a customer funnel in the following order:
> 1. Homepage visit
> 2. Exploring the site
> 3. create account
> 4. complete a transaction

Here are some of the metric that we can choose

> 1. Number of clicks (this doesn't hold when group size 1 is different than group size 2)
> 2. Click Through Rate (CTR) = Number of clicks / Number of page views
> 3. Click Through Probability = Unique Visitor who Click / Unique Visitor to Page

**Usually we use rate for usability, probability for total impact**

We can usually treat click event as a binomial distribution ( click as success , no-click as failure )

Then we can perform a hypothesis test and calculate its p-value. For more information, you can check out at 
