# This is not working with 10k+ nodes

This is a known issue, probably related to the underlying library used by neomap. Try setting "Max nodes" to a lower number, or switch to heatmap layer.

# How to see which Cypher query is actually executed in simple mode?

You can use the "Show query" blue button at the bottom of each layer definition to open a popup with the real query that will be run so that you can test it in Neo4j. 

# How to deal with Neo4j spatial?

Use the advanced mode to create a new layer and write Cypher. For instance:

    MATCH (n)
    RETURN n.location.latitude as latitude, n.location.longitude as longitude


