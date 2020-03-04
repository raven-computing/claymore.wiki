# Developer Documentation

Although all classes have Javadocs attached to them, additional documentation is being provided here to help you understand how things work and to give some examples on how to use the APIs.

* io-package: Classes responsible for serialization and reading/writing of files
  * [CSVReader & CSVWriter](https://github.com/raven-computing/claymore/wiki/CSV-Files): Working with CSV-files.
  * [DataFrameSerializer](https://github.com/raven-computing/claymore/wiki/DataFrameSerializer): Serialization support for DataFrames.
  * [ConfigurationFileHandler](https://github.com/raven-computing/claymore/wiki/ConfigurationFileHandler): Support for reading and writing of *.config* files.
  * [PropertiesFileHandler](https://github.com/raven-computing/claymore/wiki/PropertiesFileHandler): Simple parser for *.properties* files.
* struct-package: Interfaces and implementations for data structures
  * [DataFrame](https://github.com/raven-computing/claymore/wiki/DataFrames): Flexible and generally useful DataFrame implementations
  * [BitVector](https://github.com/raven-computing/claymore/wiki/BitVector): An implementation of a bit vector
  * [ProbabilisticSet](https://github.com/raven-computing/claymore/wiki/ProbabilisticSet): Memory efficient data structure with a scalable Bloom filter implementation
* util-package: Various utility-classes to make life a little bit more convenient
  * [ArgumentParser](https://github.com/raven-computing/claymore/wiki/ArgumentParser): A parser for command line arguments.
  * [Chronometer](https://github.com/raven-computing/claymore/wiki/Chronometer): A chronometer that can measure time and execute actions in the future
