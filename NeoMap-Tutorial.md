# Why using neomap?

neomap is a simple tool, integrated into Neo4j Desktop application allowing to visualize geographic data.

# Installation

Check instructions in [README](/stellasia/neomap/)

# Add a layer

## Simple configuration

- **Layer name**: used to identify a layer in the layer list and on the map

- **Node labels**: which node labels should be used. If nothing is selected, will use **all** labels.
- **Latitude property**: which node property contains the latitude coordinate (default is `latitude`)
- **Longitude property**: which node property contains the longitude coordinate (default is `longitude`)
- **Tooltip property**: property used to display tooltip on each map marker (default is `name`). If the field is empty, no tooltips are shown.

- **Layer type**: whether to show markers or a heatmap
- **Color**: shown only for "markers" layer. Select the colors to be used for markers.
- **Radius**: shown only for "heatmap" layer. Select the radius for heatmap point.
- **Max nodes**: maximum number of nodes that will be fetched and displayed. **WARNING** high number of nodes for marker layers are likely to overload your browser!

## Advanced configuration with Cypher


- **Layer name**: used to identify a layer in the layer list and on the map

- **Query**: write down the cypher query to select the nodes to be shown. The query must return:
    - `latitude`
    - `longitude`
    - `tooltip` (optional)
    All other returned columns are ignored.

- **Layer type**: whether to show markers or a heatmap
- **Color**: shown only for "markers" layer. Select the colors to be used for markers.
- **Radius**: shown only for "heatmap" layer. Select the radius for heatmap point.



