This article explains the principle of work of the _com.revizor.repos.GraphBuilder_ that helps to build a history tree.

# Idea

The first idea was to add a graphical representation of a history as it is done in many other resource. For example, this is how it lools like in Google Code:

![GWT-Cropper history graph](https://cloud.githubusercontent.com/assets/6038179/3550728/0aefa9c2-08dd-11e4-810a-0776771ddfe2.png)

Because I didn't found any ready library, I decided to create my own implementation.

# Principle

The whole functionality for displaying a graph you can find in the _com.revizor.repos.GraphBuilder_ class. The action starts with the method _prepareHistoryGraph()_. The main idea of the preparation is to add a special array of curves to eash commit.

## Array of curves

Curve - is a small piece of a graph, that has some certain shape. Let's consider any simple graph:

```
 E
[|]
 D
[|][\]
 |  C
[|][/]
 B
[|]
 A
```

Here I displayed each curve in square brackets. As you can see, there are few types of curves:

 * VERTICAL - simple vertical line, like A-B
 * SLASH - curve goes to the right, a new branch is started from the current line. Example B-C
 * BACK_SLASH - curve goes back to left, when a branch is merged to another one or branch passes aroung some another branch. Example, C-D

**Array of curves** - is the array of curve types filled for each Commit object. After the preparation it will be easy to draw it in SVG using these types.

## How branche shape is calculated

TODO: _addLinesBetweenTwoNodes - add branch by branch

## How the bracnh is drawn using SVG