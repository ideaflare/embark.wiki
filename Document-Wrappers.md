If there isn't an ID, how does one know which document to update/delete ? 

The GetAll(..), GetWhere(..) & GetBetween(..) methods return DocumentWrappers, with an ID property that is the ID of the Document, and the object saved in the Document is found in the Content property.

```csharp
// Summary:
    //     Query result wrapper with Content object, meta properties, and update and
    //     delete methods.
    public class DocumentWrapper<T>
    {
        // Summary:
        //     Deserialized Object contained in the wrapper
        public T Content { get; set; }
        
        // Summary:
        //     Int64 ID Unique to the document
        public long ID { get; }
        
        ...        
    }
```

If you don't want the Embark assigned ID - you either maintain your own kind of ID in the class, or the ID doesn't matter for a query, the Unwrap() method in Embark.Interaction namespace returns a collection of objects:

```csharp
var anonymousTable = new { Legs = 2 };
var query = new { Age = 100, OnTable = anonymousTable };

IEnumerable<Sheep> matchQueryAnonymous = io.GetWhere(query).Unwrap();

IEnumerable<Sheep> matchQueryInline = io.GetWhere(new { Age = 100, OnTable = new { Legs = 2 } }).Unwrap();
```

You can also update & delete via a Wrapper, that return false if the document doesn't exist anymore.
```csharp        
DocumentWrapper<Robot> wrapper = io.GetWrapper(id);
wrapper.Content.Arms = 6;
bool updated = wrapper.Update();
bool deleted = wrapper.Delete();
```

The DocumentWrapper also has a TimeStamp property, which is roughly the creation time of the document.
DocumentWrapper.ToString() returns DocumentWrapper.Content.ToString()

// TODO extend this wiki page.. contributions welcome!