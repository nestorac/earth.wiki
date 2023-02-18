* Todas las operaciones en arrays
* Limitamos el metorito a 1 casilla
* Que se expanda el agua sin ninguna regla, una casilla cada turno
* Empezamos a meter las reglas:
  * Por cada casilla, revisa las casillas vecinas y obtienes su altura.
  * Si la altura de la casilla vecina es mayor de cierto numero, el agua no fluye.
  * Si la altura de la casilla vecina es menor de cierto numero, el agua Si fluye.
  * Si la casilla vecina ya tiene agua, el agua no fluye.

# Algoritmo para el fujo de agua (aconsejado por ChatGPT):

There are several algorithms that can be used to compute the flow of water over a terrain, but one widely used approach is the digital elevation model (DEM) based method. This method is based on the analysis of a DEM, which is a digital representation of the terrain's surface that provides the elevation values of each point.

Here are some resources where you can find information about this algorithm and other related methods:

1. The Hydrology Toolbox for ArcGIS: This is a software tool developed by ESRI that provides a suite of tools for analyzing and modeling hydrological processes. It includes a flow direction tool that implements the DEM-based method for computing the flow of water over a terrain. You can find more information about this tool and related methods [on the ESRI website](https://pro.arcgis.com/en/pro-app/latest/tool-reference/spatial-analyst/an-overview-of-the-hydrology-tools.htm).

1. The TauDEM: This is a free and open-source software package developed by the US Army Corps of Engineers that provides a suite of tools for processing DEM data and computing hydrologic parameters. It includes a flow direction tool that implements the DEM-based method and other related methods. You can find more information about this tool and related methods [on the TauDEM website](https://hydrology.usu.edu/taudem/taudem5/).

1. The book "[GIS and Geocomputation for Water Resource Science and Engineering](https://onlinelibrary.wiley.com/doi/book/10.1002/9781118826171)": This is a book written by Barnali Dixon and Venkatesh Uddameri that provides an introduction to GIS and geocomputation for water resource science and engineering. It includes a chapter that covers the DEM-based method and other related methods for computing the flow of water over a terrain.

1. The research paper "A Review of Algorithms for Flow-Direction and Watershed Delineation": This is a paper written by Daniel J. Evans and others that provides a review of the algorithms for flow-direction and watershed delineation. It includes a detailed discussion of the DEM-based method and other related methods. You can find this paper on the ScienceDirect website.