## [forna](https://github.com/ViennaRNA/forna) 
Like many other frameworks, forna is based on d3.js, and depends on Bootstrap and Knockout.js for rendering its framework. Its only purpose is displaying RNA secondary structures, and is thus perfect for our project. 

Besides rendering given structures, it also has the capabilities to compute MFE structures at 37°C on its own, which is not optimal for our purposes, as we want to display a structure as predicted by the Nussinov-Algorithm. As it is purpose-built, rendering a RNA secondary structure is extremely easy, but not very customizable, which is sufficient in our case.

## [d3.js](https://github.com/d3/d3/wiki)
D3.js, short for Data Driven Documents, is the most often used JavaScript framework, and for good reason. It supports virtually every form of visualization of data, as well as other QoL improvements, similar to jQuery. Among its many features, it supports rendering network graphs, which can be easily customized as RNA secondary structures. Despite its huge set of options, it is simple to use, understand and debug, though not quite as easy as the two other frameworks. 

## [vis.js](https://visjs.github.io/vis-network/docs/network/)
Vis.js is a visualization framework that supports labeling for graph nodes and edges. It has the ability to be integrated into vue with additional modules. Furthermore, it is very easy to use at a beginner level, which is greatly beneficial in our case, but limited customizability can become an issue later in the project. Another drawback is the fact that vis.js has limited layouts and algorithms, which may or may not be sufficient for our project. In general, it offers much less than d3.js, but offers some visualization at a more basic level.

## Recommendation
As [forna](https://github.com/ViennaRNA/forna)  is purpose-built for our project’s main challenge, we recommend using it to display the RNA secondary structure, mainly because of its ease of use for the given task. We also recommend using [d3.js](https://github.com/d3/d3/wiki) alongside forna, not only because it is easily capable of rendering the DP matrix used in the Nussinov algorithm, but because of its many QoL improvements when using TypeScript. 