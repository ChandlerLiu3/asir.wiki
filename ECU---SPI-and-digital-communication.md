Excerpt from Wikipedia:
 ![spi timing](http://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/SPI_timing_diagram2.svg/800px-SPI_timing_diagram2.svg.png)


1. CPHA=0 means sample on the leading (first) clock edge (red vertical lines). 
2. CPHA=1 means sample on the trailing (second) clock edge (blue vertical lines). 
  * Regardless of whether that clock edge is rising or falling. 
  * Note that with CPHA=0, the data must be stable for a half cycle before the first clock cycle.
