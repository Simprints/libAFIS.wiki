# Welcome to the libAFIS wiki!

## Summary
[SourceAFIS](https://sourceafis.angeloflogic.com/) is currently the best open-source automatic fingerprint identification system (AFIS) available. However the main implementation is written in C# with a focus on the .NET framework. To make SourceAFIS faster and more versatile [SimPrints](http://www.simprints.com) and [Redgate](http://redgate.com) created an open source port of the code base in C called libAFIS. Being in C this version is platform independent allowing it to run on almost any device, from embedded targets to Android. This will enable mobile health to reach millions of people around the world.

## Project overview
libAFIS has two parts, an Extractor and a Matcher.  The Extractor is by far the more complex of the two.  It's purpose is to transform an image of a fingerprint into an ISO standard fingerprint template.  It does this in a number of steps:

### Extraction:
1. [[Segmentation|Segmentation]]
- [[Orientation map|Orientation map]]
- [[Enhancement|Enhancement]]
- [[Binarisation|Binarisation]]
- [[Ridge thinning|Ridge thinning]]
- [[Minutiae detection|Minutiae detection]]
- [[Minutiae filtering|Minutiae filtering]]

### [[Matching|Matching]]