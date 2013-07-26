# Welcome to the Cubico Unit Conversion & Measurement library documentation

## Overview
The UnitConverter API is an open source project that gives the ability to take measurements and provide basic operations on those measurements, even if the measurements are in different units of measure.


### Examples
Lets assume that we have a measurement of 5ft and we would like to subtract that by 10cm.

var length = new Measurement(5, "feet");

var less = new Measurement(10, "cm");

var result = length - less;
//result = "";


### Road Map
* Planning to add enum support for each unit type and unit of measure, something along the lines of...
UnitTypes.Length or UnitTypes.Mass
Units.Inch or Units.Pounds

var length = new Measurement(5, Units.Feet);

* Currently the Measurement class only takes in doubles as the numeric component.  Planning to add support for all numerical types such as Integers, Decimals, Singles, etc.

* Performance tweaks
* Create a NuGet package
* Add a Math module for well known formulas
* Arbitrary Precision