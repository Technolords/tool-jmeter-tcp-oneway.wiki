Back to [home](https://github.com/Technolords/tool-jmeter-tcp-oneway/wiki)

# Configuration

#### Index
- [Introduction](Configuration#introduction)
- [Use case: custom tcp sampler](Configuration#use-case-custom-tcp-sampler)

## Introduction
This page explains how to configure the custom tcp handler.

## Use case: custom tcp sampler
There is only one use case which is based on the TCP sampler. The screenshot below shows the TCP sampler
window opened, and instead of specifying the standard class `TCPClientImpl`, you have to use
`TCPOnewayClientImpl` and you're done.

![use-case](https://github.com/Technolords/tool-jmeter-tcp-oneway/blob/master/github/images/use-cases/custom-tcp-samper-usage.png)

As the implementation uses the same package name as the `TCPClientImpl` class, no further prefixing needs to be
done.