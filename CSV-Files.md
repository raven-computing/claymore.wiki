# CSVFileReader & CSVFileWriter

CSV (**C**omma **S**eparated **V**alues) is a very widespread file format. The content of such files can be easily represented with DataFrames. If you don't know what a DataFrame is, read [this](https://github.com/raven-computing/claymore/wiki/DataFrames) first.
To make working with CSV-files easy, the *io-package* provides the *CSVFileReader* and *CSVFileWriter* classes.

## Reading CSV-files

Let's say that you have a CSV-file "myFile.csv" with the following content:
```
id,name,age
100,Seth McFarlane,31
101,Peter Griffin,39
102,Adam West,23
103,Joe Swanson,34
104,Glenn Quagmire,43
```
You can read the content of that file by constructing a *CSVFileReader* object and then calling *read()* on it. The constructor takes the file as an argument. Either as a *File* object or directly as a *String*.
Since the above file has a header (the first line describing the columns), you should also specify that when constructing the reader:
```
CSVFileReader csv = new CSVFileReader("myFile.csv", true);
DataFrame df = csv.read();
```
The boolean flag in the above example indicates whether the first line should be treated as a header. You can then reference the columns in the returned DataFrame directly by their name. 
The CSVFileReader uses a comma (',') as the default separator. If the values in the above file were separated by a semicolon (';') rather than a comma, then you need to specify that by calling:
```
csv.useSeparator(';');
```
The DataFame returned by *read()* can then be used like any other DataFrame.
Of course, if you want to use the default configuration anyway you can also read a CSV-file in one line:
```
DataFrame df = new CSVFileReader("myFile.csv", true).read();
```
However, an important thing to notice is that all columns in the returned DataFrame are of type *String*. That's because we didn't specify the column types to use in the above example. Now, maybe in some situations that's not relevant, but perhaps you want the returned DataFrame to consist of properly typed columns. So you can specify, either in the constructor or the *useColumnTypes()* method, to use a specific type for each column. For example:
```
DataFrame df = new CSVFileReader("myFile.csv", true, Integer.class, String.class, Byte.class).read();
```
or equivalently:
```
CSVFileReader csv = new CSVFileReader("myFile.csv", true);
csv.useColumnTypes(Integer.class, String.class, Byte.class);
DataFrame df = csv.read();
```
So the first column will be an *IntColumn*, the second column a *StringColumn* and the third column a *ByteColumn*.

#### Reading large files

If your CSV-file is rather large (we are talking about millions of lines) then reading the entire file might take several seconds. In many cases it's not desirable to perform such heavy operations on the main thread. Therefore both CSVFileReader and CSVFileWriter provide *parallel\*()* methods which perform the same operation as their non-parallel counterpart, but on a background thread. 
So if you want to read your CSV-file in the background, simply pass a callback to the *parallelRead()* method like this:
```
new CSVFileReader("myFile.csv", true).parallelRead(new ConcurrentReader(){
	@Override
	public void onRead(DataFrame df){
		//called when finished
	}
});
```
Once the background thread finishes, it will pass the DataFrame to the callback so you can use it.
Since *ConcurrentReader* is a functional interface, you could make the above code a little bit more concise by using lambda expressions:
```
new CSVFileReader("myFile.csv", true).parallelRead((df) -> { });
```

## Writing to CSV-files

Persisting a DataFrame to a CSV-file is just as easy as reading one. Simply construct a *CSVFileWriter* object and pass the DataFrame you want to persist to its *write()* method:
```
new CSVFileWriter("myFile.csv").write(df);
```
Again, if you want a different separator, for example a semicolon, you must do something like this:
```
CSVFileWriter csv = new CSVFileWriter("myFile.csv");
csv.useSeparator(';');
csv.write(df);
```
>NOTE: If the DataFrame you want to persist has any column names set, they will be used as a header for the CSV-file.

#### Writing large files

As already mentioned, you can also perform a write operation in the background. The callback notifies you when the background thread finishes, passing a reference to the file that got written to it.
```
new CSVFileWriter("myFile.csv").parallelWrite(df, new ConcurrentWriter(){
	@Override
	public void onWritten(File file){
		//called when finished
	}
});
```
>NOTE: You can also pass *null* to the callback argument if you don't need to get notified.

Again, using lambdas makes the whole thing a little bit prettier:
```
new CSVFileWriter("myFile.csv").parallelWrite(df, (file) -> { });
```