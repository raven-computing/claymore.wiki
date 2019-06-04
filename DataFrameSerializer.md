# DataFrameSerializer

Serialization support for DataFrames is provided and implemented by the *DataFrameSerializer* class. It is responsible for both serializing and deserializing DataFrames.

## Serialization

Serializing a DataFrame is really easy. Just pass the DataFrame you want to serialize to the static *serialize()* method:
```
byte[] bytes = DataFrameSerializer.serialize(df);
```
That's it. The returned array of bytes represents your DataFrame in a serialized form. All information about column names and types is preserved.

#### Write to a file

You can persist any DataFrame to a file. But don't just write the bytes from above example into a file. Instead use the *writeFile()* method:
```
DataFrameSerializer.writeFile("myFile.df", df);
```
The above code will create a file named "myFile.df" which persists your DataFrame to the filesystem. The bytes written to that file are compressed, making it smaller in size. However, because of that you won't be able to open *.df* files in your standard editor and change specific entries of your DataFrame. You can use the [Icecrusher](https://github.com/raven-computing/icecrusher) editor to view and modify any *.df* file. If you need your file to be human readable, consider using a [CSVFileWriter](https://github.com/raven-computing/claymore/wiki/CSV-Files).
If your DataFrame is relatively large, then writing the entire file might take several seconds. In many cases it's not desirable to perform such heavy operations on the main thread. Therefore both *readFile()* and *writeFile()* provide *parallel\*()* methods which perform the same operation as their non-parallel counterpart, but on a background thread. 
So if you want to persist your DataFrame in the background, simply call *parallelWriteFile()* instead of *writeFile()*. You can optionally pass a callback to the *parallelWriteFile()* method to get notified when the background operation has finished:
```
DataFrameSerializer.parallelWriteFile("myFile.df", df, new ConcurrentWriter(){
	@Override
	public void onWritten(File file){
		//called when finished
	}
});
```
Since *ConcurrentWriter* is a functional interface, you could make the above code a little bit more concise by using lambda expressions:
```
DataFrameSerializer.parallelWriteFile("myFile.df", df, (file) -> { });
```

#### Encode to Base64

You can also serialize your DataFrame to a Base64 encoded string.
```
String encoded = DataFrameSerializer.toBase64(df);
```

## Deserialization

As already mentioned in the introduction, the *DataFrameSerializer* class is also responsible for deserialization.
So, if you still have the array of bytes from the first example, you could do the following to get the original DataFrame back:
```
DataFrame df = DataFrameSerializer.deserialize(bytes);
```

#### Read a file

You can read a *.df* file from the filesystem by calling:
```
DataFrame df = DataFrameSerializer.readFile("myFile.df");
```
If the DataFrame had any column names set when you persisted it, they will be restored, as well as all concrete column types.
Also, you can perform a read operation in the background. The callback notifies you when the background thread finishes, passing a reference of the DataFrame to the callback argument:
```
DataFrameSerializer.parallelReadFile("myFile.df", new ConcurrentReader(){
	@Override
	public void onRead(DataFrame df){
		//called when finished
	}
});
```
or equivalently with lambdas:
```
DataFrameSerializer.parallelReadFile("myFile.df", (df) -> { });
```

#### Decode Base64

Of course, you can also deserialize the Base64 encoded string we created earlier:

```
DataFrame df = DataFrameSerializer.fromBase64(encoded);
```