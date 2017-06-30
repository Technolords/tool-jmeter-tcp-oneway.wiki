Back to [home](https://github.com/Technolords/tool-jmeter-tcp-oneway/wiki)

# Installation

#### Index
- [Introduction](Installation#introduction)
- [Installation](Installation#installation-1)

## Introduction
This page describes the installation procedure of the custom tcp sampler.

## Installation
The installation is straight forward, and relies on the fact that JMeter has it's own classloader which
makes all the existing samplers available. So, all you need to do is to place the jar file in the `lib` folder
of the JMeter installation.

So either:
- checkout and build the jar file yourself using Maven.
- copy from Maven Central