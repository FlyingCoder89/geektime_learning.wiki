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

4 categorical of summary metric: 
> 1. Sum and counts
> 2. Mean, Median and Percentiles
> 3. Probability and rates
> 4. Ratios

<img width="497" alt="image" src="https://user-images.githubusercontent.com/19599458/159618070-6e53e826-1f6f-4935-9d6c-acc09f403732.png">

Here are some of the metric that we can choose

> 1. Number of clicks (this doesn't hold when group size 1 is different than group size 2)
> 2. Click Through Rate (CTR) = Number of clicks / Number of page views
> 3. Click Through Probability = Unique Visitor who Click / Unique Visitor to Page

**Usually we use rate for usability, probability for total impact**

**Don't choose metric that either too long to obtain or don't have access to the data**

We can usually treat click event as a binomial distribution ( click as success , no-click as failure )

Then we can perform a hypothesis test and calculate its p-value. For more information, you can check out at [Statistic ](https://github.com/dwu12/rice-learn/wiki/Statistic)

Throughout A/B test, we need to consider:
> 1. check invariant (sanity check)
> 2. evaluation
> > * High level business : revenue, market share, financial sustainability
> > * Detailed metric : user experience

## Policy and Ethics for Experiments

Participates should be adequately protected. There are 4 type of consideration.
1. Risk
> * What risk is the participant undertaking?
> * Whether risk exceeds of minimal risk?

2. Benefit
> * What benefits might result from the study?

3. Choice / Alternative 
> * What other choice do participants have?

4. Privacy / Data Sensitivity
> * What Data is being collected?
> * What is the expectation of privacy and confidentially 

**The exact timestamps could be enough information to link the data to a specific person (health, wealth)**

User consent:
> 1. Informed User?
> 2. What user identifiers are tired to the data?
> 3. What type of data is being collected?
> 4. What is the level of confidentially and security?

Need to consider:
> 1. Are participants facing more than minimal risk?
> 2. Do participants understand what data is being gathered?
> 3. Is that data identifiable?
> 4. How is the data handled?

## External Data 
We can gather additional data from : 
> 1. User experience Research
> >  * [+]Good for brainstorming
> >  * [+]Can use special equipment
> >  * [-]want to validate result
> 2. Focus group
> 3. Survey
> 4. Retrospective analysis: Research method that is used when the outcome of an event is already known
> 5. Experiment

## Other test we can use 
1. sign-test
> * When there is non-parametric test
2. AA Test
> * Check the underlying variability (make sure A/B test result only come from the experiment, not group themselves) 
> * For example : 
> > 1. randomization function fully random
> > 2. bias
> > 3. population effect
> * Use Post AA Test to check learning effect (whether a user is adapt or not)

Use of AA test ( Pre AA -> AB -> Post AA):
> * Compute results to what you expect (sanity check)
> * Estimate variance and calculate confidence
> * Directly estimate confidence interval


3. Bootstrap:
> * Random sample from each side ( control, experiment )
> * Use as a simulated experiment 
> * Repeat to get many experiments

## Unit of diversion
1. User_id:
> * Stable, unchanging, personally identified

2. Anonymous id
> * change when you switch browser or device
> * user can clear cookies

3. Event
> * No consistent experience
> * use only for non-user-visible changes

4. Device Id
> * Only available for mobile
> * tied to specific device
> * unchangeable by user

5. IP
> * change location will change IP