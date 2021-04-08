# Balancing a Binary Search Tree
A core component of NLP is analyzing and managing large datasets. For example, in Sentiment Analysis of text it has become common to rely on datasets of minimally 15 000 tagged phrases to train a classification algorithm. Accessing these phrases for classification can be optimized by storing the data within a BST (_Binary Search Tree_) that makes data quickly accessible with exponentially recurring element comparisons with the search criteria. 

My first attempt at constructing a BST is located in the 'BinarySearchTree' folder at the root of this repository [here](https://github.com/amkaminski/Portfolio/tree/main/BinarySearchTree/src).

Working through it I was challenged by the concept of balancing the search tree, being able to call on functionality that evenly distributed the data. Initially I thought it would balance automatically with the Insert function in the BSTree .cpp file, I was sorely disappointed. The real challenge is the balancing of the tree itself- continually redistributing the data throughout the structure while elements are inserted, altered or deleted.


### Before Balancing:

![BeforeBalancingPNG](https://github.com/amkaminski/Portfolio/blob/main/BinarySearchTree/docs/BeforeBalance.PNG)

Each element displayed here represents a Node in the tree. The benefit of recursive searching is that each Node points to two more and the search function can extend to both, but if each Node only has one branch only two iterations of the search function can search through the entire tree. The goal was to load two more Nodes onto each.


### After Balancing:

![AfterBalancePNG](https://github.com/amkaminski/Portfolio/blob/main/BinarySearchTree/docs/AfterBalance.PNG)

I found that the key to sorting a binary search tree isn't by inserting each element in an ordered list sequentially but rather by taking the set and dividing it by its central element into two subsets and repeating the process. This can be accomplished by calling a function that executes this process within the function itself. This minimizes the code written and reduces the time to search the tree.


With this functionality I can compare words within a dataset to those within the search tree. For example, here I can verify correct spellings, with the incorrect spellings highlighted in red below. 

![SpellCheckPNG](https://github.com/amkaminski/Portfolio/blob/main/BinarySearchTree/docs/SpellCheck.PNG)
