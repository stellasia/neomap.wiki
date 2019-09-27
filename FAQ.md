# How to deal with Neo4j spatial?

Use the advanced mode to create a new layer and write Cypher. For instance:

    MATCH (n)
    RETURN n.point.x as longitude, n.point.y as latitude


