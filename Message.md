# Question Frame

## Type

## Dimension

## Condition

# Answer Frame

## Original Question

## Response

## Meta Data

Some details can be added to enhance the expressivity and content of the answer. Despite containing the result of the query performed, an Answer Frame might have extra information - Meta Data - regarding the cardinality of the results, the type of negative answer, a denial strategy and a lot more. 

All this information can be added during the query process to the answer frame in order to improve its expressivity. 
Later, Natural Language Generators, Emotion based Architectures and other systems can use this details to increase the expressiveness of the human/agent communication.

The following table describes the Meta Data used for our Virtual Suspect:

| Tag           | Value          | Description                                   | 
|---------------|----------------|-----------------------------------------------|
|negative-answer| zero-cardinalty| the Answer is empty because no match was found|
|negative-answer| non-remember   | Agent can't remember the answer               |
|negative-answer| denial         | Agent does not want to answer the question    |
|special-answer | irrelevant     | Agent thinks he should not talk about it      |