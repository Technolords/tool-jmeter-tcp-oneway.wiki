Back to [home](https://github.com/Technolords/tool-jmeter-tcp-oneway/wiki)

# Research

#### Index
- [Introduction](Research#introduction)
- [Extension](Research#extension)
- [References](Research#references)

## Introduction
This page describes the research done, in order to come to a solution. From functional point of view
we want to send data only, and trick JMeter to ignore reads (from a socket).

## Extension
The idea is to extend from the `AbstractTCPClient` and ignore the reading part. In addition, the package
(namespace) will be kept the same so the configuration will not become more complicated in the GUI. Lastly,
the idea is to generate a small Jar and put this in the lib folder of JMeter so the custom class will be
picked up.

See also: https://github.com/apache/jmeter/tree/trunk/src/protocol/tcp/org/apache/jmeter/protocol/tcp/sampler

## References
The following references are noteworthy, ordered by alphabet:

URL | Description
----|------------
[Apache](https://jmeter.apache.org/api/) | Apache: Jmeter Java doc
[Github](https://github.com/apache/jmeter) | Github: mirror of apache's JMeter code repository