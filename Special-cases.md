# Special cases

While `Serializer` is very general in nature and works for most types of objects, there are certain types that it just cannot (de)serialize due to their fundamental nature. Examples of such types are unmanaged types (`string`, `char`, `bool`, numeric types like `int`, `float`, etc), collections, arrays, and so on.

**GDSerializer** handles the (de)serialization of these types by utilising more specialized implementations of `ISerializer`, designed to work for very specific types only.  
`Serializer` knows about these specific serializer implementations, and so whenever it encounters a type that it cannot (de)serialize, it will automatically delegate the job to a more suitable serializer type.

# Unmanaged types

The `SimpleSerializer` class handles (de)serialization of most unmanaged types. This includes:
- `string`
- `char`
- `bool`
- `sbyte`
- `byte`
- `short`
- `ushort`
- `int`
- `uint`
- `long`
- `ulong`
- `float`
- `double`
- `decimal`

All of these are simply serialized as a single text node inside an element node, and deserialized by using the relevant `Parse()` method.  
For instance, the string `"hello world"` would be serialized as:
```xml
<System.String>hello world</System.String>
```
The number `99` (`int`) would be serialized as:
```xml
<System.Int32>99</System.Int32>
```
and so on.

# Collections

Collections differ from most other types in the sense that they hold references to multiple other objects (usually of the same type). This means that `Serializer` cannot be used to (de)serialize them, as it will have no way of iterating over the collection, or treating child XML nodes as separate items belonging to the collection.

The `CollectionSerializer` class handles (de)serialization of collections. More specifically, it can serialize and deserialize most types that implement `ICollection<T>`.

Collections will be serialized as an XML node with multiple child nodes named `item`. For example, a `List<string>` containing the strings `"hello"` and `"world"` will be serialized as follows:
```xml
<Collection Type="System.Collections.Generic.List`1[System.String]">
    <item>hello</item>
    <item>world</item>
</Collection>
```

# Dictionaries

Dictionaries are a slightly more special kind of collection. Technically, a type that implements `IDictionary<TKey, TValue>` also implements `ICollection<KeyValuePair<TKey, TValue>>`, but it cannot be (de)serialized by `CollectionSerializer` as `KeyValuePair<TKey, TValue>` has no parameterless constructor and no setters on its properties.

The `DictionarySerializer` class therefore handles (de)serialization of most types that implement `IDictionary<TKey, TValue>`.

Like collections, dictionaries will also be serialized as an XML node with multiple child nodes named `item`. However, each `item` node will have a child `key` node and a child `value` node, which will hold the key and value of the key-value pair. For example, a `Dictionary<int, string>` containing the pairs `(1, "one")`, `(2, "two")`, and `(3, "three")` would be serialized as follows:
```xml
<Dictionary Type="System.Collections.Generic.Dictionary`2[System.Int32,System.String]">
    <item>
        <key>1</key>
        <value>one</value>
    </item>
    <item>
        <key>2</key>
        <value>two</value>
    </item>
    <item>
        <key>3</key>
        <value>three</value>
    </item>
</Dictionary>
```

Note that if a field or property of an object is declared simply as an `IDictionary<TKey, TValue>`, or `typeof(IDictionary<TKey, TValue>)` is passed to the serializer as the optional type argument, it will (de)serialize using `Dictionary<TKey, TValue>` as the concrete type.

# Enumerables

Not to be confused with `enum`.

In many cases, it may be desirable to expose a field or property as an `IEnumerable<T>` rather than a collection or a more concrete type. In this case, `CollectionSerializer` cannot help again - but `EnumerableSerializer` can.

If a field or property is declared simply as an `IEnumerable<T>`, or `typeof(IEnumerable<T>)` is passed to the serializer as the optional type argument, it will automatically (de)serialize it as a `List<T>`. In other words, members declared simply as `IEnumerable<T>` will be treated as `List<T>`.