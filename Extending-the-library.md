# Extending the library with own classes
The library can easily be extended by own classes, which then can be filled with new functionality. There are different scenarios for extending given classes of the library, and different ways to do it.

## Scenario 1: Standard in-memory modelling, ignore im- and export
Simple and straight forward, since the user only has to implement the given interface of a model component to create a new own component. Here, only parts of the model components might be implemented by new classes, or all of them. Every existing standard implementation of a component contained in the alps.java.api which interacts with other components is implemented against interfaces, so explicit implementations of components can be easily replaced

***

## Scenario 2: Parse standard elements from an ontology to own/new implementations
As described in [Import](https://github.com/sanjasm/alps.java.api/wiki/Import-Export-(Parsing)#import) under section import, a model might be imported from an ontology. There are scenarios where a user might want that a standard model is parsed to special new classes containing additional functionality.

Example: A model should be loaded and exported to Visio for visualization. Therefore, every model element should also contain a corresponding VisioShape representing this model element. All model elements should not be parsed to the standard library implementation, but to a new, self-defined Visio implementation

![ExtendVisioSubject](https://github.com/sanjasm/alps.java.api/blob/master/ExtendVisioSubject.png?raw=true)
(Source: [alps.java.api](https://github.com/I2PM/alps.net.api/wiki/Extending-the-library))


### Solution Part 1: Modify the new class
To understand this, it cannot hurt to take a look on how the ontology parser works. Read more about it in [Import: Understanding the parser](https://github.com/sanjasm/alps.java.api/wiki/Import-Export-(Parsing)#additional-understanding-the-parser).

Once we have our own implementation of ontology classes (like in the image above a class `VisioFullySpecifiedSubject` extending the basic implementation `FullySpecifiedSubject` from the library), we can modify the parser to parse the ontology classes to our implementation.

The importer searches for possible classes using the [ReflectiveEnumerator](https://github.com/sanjasm/alps.java.api/blob/master/src/main/java/alps/java/api/util/ReflectiveEnumerator.java) class. The ReflectiveEnumerator only searches inside the library's assembly for classes. 

The ReflectiveEnumerator will only use classes if the following conditions are fulfilled:

- The class is a child class of the PASSProcessModelElement class
- The class has a **public** default constructor. _This condition exists because the code creates initially an empty instance of each class. These empty instances are stored in the parsing dictionary._
- The class must override the method

```java
IParseablePASSProcessModelElement getParsedInstance();
```

It should return a new and fresh instance of the class. This method is used every time an ontology instance is parsed to a java instance.

The class then should look like this:

```java
public class VisioFullySpecifiedSubject extends FullySpecifiedSubject implements IVisioExportableWithShape
    {
        private Visio.Shape shape;
        // the constructor that is used for  the method getParsedInstance() and also for creating an empty class instance for the java class tree
        public VisioFullySpecifiedSubject() {}

        // another constructor
        public VisioFullySpecifiedSubject(String exampleBaseArgument){
            super(exampleBaseArgument);
        }
        @Override
        public IParseablePASSProcessModelElement getParsedInstance()
        {
            return new VisioFullySpecifiedSubject();
        }

        public Visio.Shape getShape()
        {
            return shape;
        }

        public void setShape(Visio.Shape shape)
        {
            this.shape = shape;
        }
    }
```

Now, the parser knows about the class. To pair it with the right ontology class, the method

```java
String getClassName();
```
inherited by interface [IParseablePASSProcessModelElement](https://github.com/sanjasm/alps.java.api/blob/master/src/main/java/alps/java/api/parsing/IParseablePASSProcessModelElement.java) must return the name of the ontology class. As we extend the standard implementation of the FullySpecifiedSubject in our example, this condition is already fulfilled.

### Solution Part 2: Changing the class factory of the parser

The parsing dictionary will now contain 2 instances for the ontology class name "FullySpecifiedSubject". The factory finally decides which class is taken to create new instances. To assure that the new class is chosen, it is best to create an own factory (i.e. extend the [BasicPASSProcessModelElementFactory](https://github.com/sanjasm/alps.java.api/blob/master/src/main/java/alps/java/api/parsing/BasicPASSProcessModelElementFactory.java)). It might look like this:

```java
public class VisioClassFactory extends BasicPASSProcessModelElementFactory
    {
        @Override
        protected Map.Entry<IParseablePASSProcessModelElement, String> decideForElement
            (Map<IParseablePASSProcessModelElement, String> possibleElements)
        {
            for(Map.Entry<IParseablePASSProcessModelElement, String> pair in possibleElements.entrySet())
            {
                if(pair.Key instanceof IVisioExportable) return pair;
            }
            return super.decideForElement(possibleElements);
        }
    }
```

the factory can then be injected into the importer calling

```java
importer.setModelElementFactory(new VisioClassFactory());
```

Now the importer parses instances always to classes of type `IVisioExportableWithShape` if it finds matching classes.

The described solution is dynamical. Single classes must not be registered and the parser can dynamically parse new classes once they are implemented. If somehow a condition cannot be fulfilled, it is possible to skip step 1 and inject a hardcoded factory that ignores the parsing dictionary. The new classes will not appear in the parsing dictionary, but the parser might nevertheless return instances of classes that might fit to the incoming ontology class name. It might be quick but dirty, so it is advised to follow step 1 as well as step 2.

### Extending the ontology class tree as well

The previous solution covers only scenarios where the loaded ontology is unchanged and only the Java implementations are extended by new classes. It is as well possible to write new ontology classes and parse those classes to own Java class instances. To do so, it is important to remember that the parser performs a 1 on 1 mapping on both generated trees. This way, it is only possible for a new Java class to be mapped with a new ontology class if they are in the same tree layer and extend the same classes (respectively java and ontology).