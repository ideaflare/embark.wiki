If there isn't an ID, how does one know which document to update/delete ? 

The GetAll(..), GetWhere(..) & GetBetween(..) methods return DocumentWrappers, with an Document ID and a Content property which is the object saved in the Document:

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

You can also update & delete via a Wrapper, these methods return false if the document doesn't exist anymore.
```csharp        
DocumentWrapper<Robot> wrapper = io.GetWrapper(id);
wrapper.Content.Arms = 6;
bool updated = wrapper.Update();
bool deleted = wrapper.Delete();
```

DocumentWrapper.TimeStamp property is roughly the creation time of the document.

DocumentWrapper.ToString() method returns the .ToString() method result of DocumentWrapper.Content

// TODO extend this wiki page.. contributions welcome!