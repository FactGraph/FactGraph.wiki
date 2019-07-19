> Note: This is a "stream-of-consciousness" outline that probably doesn't make a lot of sense right now.

FactGraph will be a public graph database of facts (nodes), and the relationships between these facts (edges). The nodes and edges in the graph will have various weights, and these weights should propagate through the graph in order to calculate the probabilities for various answers to questions. The software should detect and report cycles and conflicts in the graph.

Core graph contributions should generally come from qualified and verified experts (with a Masters or PhD.) 

There should be a secondary "social" layer on top of the core graph. This will be very similar to [Kialo](https://www.kialo.com/)), and will encourage debate and conversation.

People should be able to sign up for a personal account, and keep track of their personal beliefs (or even start their own graph from a clean slate.) After filling in a questionnaire, the software should be able to detect any "cognitive dissonance" in their worldview. It should also show them new evidence that they should consider, and tell them if some of their beliefs are indefensible.

The software could show statistics across different regions, etc. People from different religious groups could maintain their own subset of the graph, or a separate graph that has some links to the core graph. E.g. A graph that demonstrates a Christian worldview, and includes all the teachings from the Bible. (Perhaps the software could eventually calculate a list of inconsistencies in religious texts. In the meantime, I'm sure people would like to add these manually.)

The software might also be useful for businesses who want to make better decisions (or stock traders, etc.)

It's important that we don't alienate people with different beliefs, and we don't try to impose our own worldview on others. The truth should arise naturally, and it should not be forced. The software must allow for some level of conflict and cognitive dissonance. (This means that we should even allow Scientologists to enumerate their beliefs and somehow contribute to the graph.)

### Examples

* Q: Is the earth ~4.543 billion years old?
  * Probability: 99.999999999999999999999...999%
  * Reference all evidence from the following pages:
    * https://en.wikipedia.org/wiki/Age_of_the_Earth
    * https://rationalwiki.org/wiki/Age_of_the_Earth
    * https://rationalwiki.org/wiki/Evidence_against_a_recent_creation 
    * > (Although I don't really know what this will look like yet.)
  * ====> Is the earth less than 10,000 years old?
    * Probability: 0.000000000000000000...001%
    * ====> Can the book of Genesis in the Old Testament of the Bible be taken literally?
      * Probability: 0.000000000000000000...001%
  * ====> Did humans evolve from single celled organisms?
    * Probability: 99.999999999999999999999...999%
    * ====> Did God create humans?
      * Probability: 0.000000000000000000...001%