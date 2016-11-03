Getting started
===============

Install the NuGet package:

```
Install-Package IronStone.Moldinium
```

Mark your assembly for model creation by putting this line in your `AssemblyInfo.cs`:

```
[assembly: IronStone.Moldinium.MoldiniumArchetypes]
```

Then, if you're impatient, just look at [this sample](https://github.com/jtheisen/moldinium/blob/master/SampleApp/CartEditorModels.cs) as a starting point. It's largely Knockout's [Cart Editor sample](http://knockoutjs.com/examples/cartEditor.html) migrated to C# with Moldinium.

Archetypes
==========

You define your models by implementing the empty `IModel` interface. Those classes
are then called archetypes, as they describe all relevant parts of your model.
The interface exists only as a marker to make clear which classes are supposed to be
archetypes and those will then have `INotifyPropertyChanged` implemented for them for
all properties that are abstract or virtual.

Since runtime code generation works by creating derived implementations from your
archetypes, you can't instantiate your models by using your own constructors, and the
archetypes can't have any constructors safe the default one.

Creating models is done by calling `Models.Create<MyModel>()`, which returns a
new instance of a class derived from your `MyModel` archetype.

Dependency Tracking
===================

It's important to understand how dependency tracking works in order to debug
scenarios in which it doesn't work.

Moldinium's dependency tracking doesn't use `INotifyPropertyChanged` itself to
subscribe to dependencies, but an entirely different, new mechanism.

Things that allow to be tracked automatically are called *watchable*. There is no
relation between an object implementing `INotifyPropertyChanged` and a property
being watchable, except that the properties of Moldinium models happen to be both.

In fact, you can create watchable variables that are not properties of any model directly:

```
var myVariable = Watchable.Var("world");

var myValue = Watchable.Eval(() => "Hello, " + myVariable);
```

You can reference to `myVariable.Value` from a virtual archetype getter and
`INotifyPropertyChanged` will be triggered on setting `myVariable.Value`. `myValue`
behaves the same, and also note that the string concatenation will only be executed
once at the beginning and each time the only dependency `myVariable` changes - all
computations are cached.

You can also subscribe directly on such watchables:

```
var subscription = myValue.Subscribe(() => { /* do something */ });
```

You have to make sure that everything that can be a dependency is in fact watchable.

For example, if one of your virtual archetype properties depends on a property that is
not virtual or abstract but a simple property backed by a field, changes to that
field will not be trackable, obviously.

A more subtle case is that of collections. Take this example:

```
public abstract class MyModel : IModel
{
    // Bad!
    public virtual List<Int32> Items { get; set; }
        = new List<Int32>();

    public virtual Int32 Sum
        => Items.Sum(i => i);
}
```

The `Items` property itself is watchable, but the list in that property isn't.

That means that `Sum` will stay updated if you set a new list, but it will become
potentially incorrect if an item is added to the old one.

In this example, you will need a list type that is itself watchable, in the same
sense that `ObservableCollection<T>` is observable.

That type is `WatchableList<T>`:

```
public abstract class MyModel : IModel
{
    // Good!
    public virtual WatchableList<Int32> Items { get; set; }
        = new WatchableList<Int32>();

    public virtual Int32 Sum
        => Items.Sum(i => i);
}
```

Now `Sum` stays updated even if the collection in `Items` is modified. 

`WatchableList<T>` also implements `INotifyCollectionChanged` so that
it can serve as a proper replacement for `ObservableCollection<T>`s.

More
====

I will produce more documentation in the future, but in the meantime, if you have any problems or suggestions, please drop me a ticket.
