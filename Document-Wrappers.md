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
        
        // Summary:
        //     The creation time of the document Timestamp depends on the resolution time
        //     of the machine the document is created on.  Usually accurate to within 15
        //     milliseconds of actual created date.
        //
        // Remarks:
        //     Timestamp depends on the resolution time of the machine the document is created
        //     on.  Usually accurate to within 15 milliseconds of actual created date.
        public DateTime Timestamp { get; }
        
        // Summary:
        //     Deserialized Object contained in the wrapper
        //     Synonym for Embark.Interaction.DocumentWrapper<T>.Content
        public T Value { get; set; }

        // Summary:
        //     Delete the document from the database
        public void Delete();
        
        // Summary:
        //     ToString() of the object within the wrapper
        //
        // Returns:
        //     DocumentWrapper.Value.ToString()
        public override string ToString();
        
        // Summary:
        //     Commit document value to the database
        public bool Update();
    }
```


// TODO extend this wiki page.. contributions welcome!
// Link methods/etc.