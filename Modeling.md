# Model
## Model Elements
### Unique ID
The interface `IPASSProcessModelElement` represents all classes that can act as model element and therefor can be contained by a PASS process model. Inside a model, every element must have a unique identifier to function properly. This identifier is called the model component ID.

All constructors of classes extending the standard` PASSProcessModelElement` class contain an argument `String labelForID`. Internally, this label is used to generate a unique ID using the label. The same result may be achieved by calling 
```java
String createUniqueModelComponentID(String labelForID, boolean addLabel);
```
with the desired label. The model component ID created this way will always be unique, as it consists of the label as well as generated [guid](https://de.wikipedia.org/wiki/Globally_Unique_Identifier).

If the modeled ID should be exactly as specified by the modeling person, the method 
```java
void setModelComponentID(String id);
```
can be used. The caller of this function then is responsible for securing the uniqueness of the ID.

## The model
A PASS process model is represented by the `IPASSProcessModel` interface. The `PASSProcessModel` provides the standard functionality to model. Every action that is being modeled inside the model will as well be updated in an underlying triple store graph that the `PASSProcessModel` instance contains.

When creating a model, a baseURI must be provided as string. This uri is used as prefix for every uri appearing in the graph and only important when it comes to exporting.

Example code to create a Fully Specified Subject onto the base layer of the current model:

```java
IPASSProcessModel model = new PASSProcessModel("http://www.example.com/exampleBaseURI", "labelForMyModel");
IModelLayer layer = new ModelLayer(model, "labelForMyLayer");

// The layer is already registered in the model (because the model was passed in the constructor),
// but the layer is currently not the base layer
model.setBaseLayer(layer);
IFullySpecifiedSubject subject = new FullySpecifiedSubject(layer, "John");
```
As seen here must the layer not be added to the model by calling
 
```java
model.addElement(layer)
```
(and the subject must not be added explicitly to the layer) because model (and layer) are passed via constructor. The elements then add themselves. It is however possible to pass null in the constructor and add the element later to the containing element.

## Behavior upon delete
Every time an element might or will be removed from another element it was in relation with, a cascading delete can be triggered. A method that might remove the relation to another element contains the parameter `int removeCascadeDepth`. This might sometimes be more obvious, i.e. in 
```java
void removeIncomingTransition(string modelCompID, int removeCascadeDepth)
``` 
in interface `IState`, sometimes less, i.e. in 
```java
void setTargetState(IState targetState, int removeCascadeDepth);
```

An element being removed is asked for adjacent elements that will be removed as well. The adjacent elements are asked the same, only with removeCascadeDepth-1. The recursion ends when a depth of 0 is reached.

In the second case the parameter is needed because the method could override a previously set target state.

The parameter specifies how often a remove operation should cascade. Every element decides on its own which adjacent elements are to be deleted as well if the depth number is high enough.

See the following example where a **Send State** is being **removed** from a behavior:

![Delete Behavior Explanation](https://github.com/sanjasm/alps.java.api/blob/master/DeleteBehavior.jpg?raw=true)
(Source: [alps.java.api](https://github.com/I2PM/alps.net.api/wiki/Modeling))

There are 3 possibilities to remove this state:

1. CascadingDepth = 0 (red): The Send State itself is removed and the references in the adjacent transitions to the state are set to null. No other components are removed.
2. CascadingDepth = 1 (blue): The Send State is removed and knows that the recursive delete will only be executed ONE more time. It knows that only the adjacent elements it chooses to delete will be removed, and no more. The state offers all fitting elements for removal. It chooses the elements in a way that the outcome (the modeled behavior without the removed elements) is as consistent as possible. Therefor it chooses only the outgoing transition, leading to the Do State containing its Do Transition.
3. CascadingDepth = 2 (green): The Send State is removed and knows that the recursive delete will be executed AT LEAST TWO more times. It offers all fitting elements for removal and chooses all connected elements (both Transitions). The returned elements the will again be asked for adjacent elements to delete, this time with a CascadingDepth of 1. To achieve a consistent behavior, both Transitions choose their adjacent States to be removed.
