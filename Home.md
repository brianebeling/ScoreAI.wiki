# Welcome to the ScoreAI wiki!
You will find a documentation and some basic examples how to use the ScoreAI here.  
___
### What is ScoreAI?
ScoreAI is a framework that is supposed to create Artificial Intelligence. As the name already suggests it works with scoring different things and then deciding what to do. The framework can compare anything in any abstract and unrelated context.  
___

### How does it work?
First of all we have to introduce some words that will reocur a lot.

| Type | Description |
|-----------	|----------------------------------------------------------------------------------------	|
| AIClient  	| Defines an object that has access to the AI. Used to run or stop the AI.               	|
| Selector  	| Defines an object that chooses a qualifier.                                            	|
| Qualifier 	| Defines an object that represents some possible action(s). Has scorers attached to it. 	|
| Scorer    	| Defines an object that returns a score.                                                	|
| Action    	| Defines an object that performs an action.                                             	|

A selector is used to decide what action(s) to perform. This action(s) are represented as qualifiers. A selector can have an unlimited amount of qualifiers to choose from. A qualifier can have an unlimited amount of scorers. Scorers are used to determine the actual value of the qualifier. A qualifier also has an action which gets executed when the selector chooses the specific qualifier.

Finally we have the AIClient that has one or more selectors. The AIClient manages when to determine the best qualifier and execute the assigned action.

As you can see the whole construct is not really complex.
___

## Different types of selectors
| Type | Description |
|-----------	|----------------------------------------------------------------------------------------	|
| HighestScoresWinSelector | Selects the qualifier with the highest score |
| FirstScoreAboveScorer | Selects the first qualifier scoring above a threshold |

>**You can create your own selector through creating a class which derives from ISelector or SelectorBase**

## Different types of qualifiers
| Type | Description |
|-----------	|----------------------------------------------------------------------------------------	|
| AllOrNothingQualifier  | Scores nothing when one scorer is 0. Otherwise scores the sum of all qualifiers|
| FixedScoreQualifier    | Scores a fixed value. Therefore scorers can't be attached to it. |
| SumOfChildrenQualifier | Scores the sum of all scorers |
| SumWhileAboveThreshold | Scores the sum of all scorers and stops when a scorer is not above a threshold. |

>**You can create your own qualifiers through creating a class which derives from IQualifier or QualifierBase**


## Different types of actions
| Type | Description |
|-----------	|----------------------------------------------------------------------------------------	|
| CompositeAction | Executes a bunch of actions assigned to it |
| SelectorAction | Action that runs another selector  |

>**You can create your own actions through creating a class which derives from IAction or ActionBase**

