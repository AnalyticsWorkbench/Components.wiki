Welcome to the Components wiki!


h1. Data formats

h2. Sisob Graph Format (SGF)
Network representations ([[SGF example]]).
`
NETWORK := { metadata , data }
    metadata := { directed, datalinks, name, description+, nodeproperties+, edgeproperties+ }
        directed := "true"|"false"
        datalinks := [filenames] // Order of data files. Only relevant if there are multiple files to process.
        name := STRING // Name of the graph.
        description := STRING
        nodeproperties := [propertyObj]
        edgeproperties := [propertyObj]
            propertyObj := { name+, property, parsingtype }
                property := STRING // Must refer to a node attribute. See definition of 'node' below.
                parsingtype := "int"|"double"|"string"

    data := { nodes, edges }
        nodes := [nodeObj]
            nodeObj := { id, label, ... }
                id := STRING
                label := STRING
        edges := [edgeObj]
            edgeObj := { id, source, target, ... }
                source := STRING // Must refer to a node id.
                target := STRING // Must refer to a node id.
        ... := STRING // Node and edge properties. Ignored by most components if not specified as node or edge properties in the metadata (see above).
`
            
h2. Sisob Data Table Format (STF)
Representation of tabular data ([[STF example]])
`
TABLE := { metadata , data }
    metadata := { directed, datalinks, name, description+, properties }
        datalinks := [filenames] // Order of data files. Only relevant if there are multiple files to process.
        name := STRING // Name of the graph.
        description := STRING
        properties := [propertyObj]
            propertyObj := { name+, property, parsingtype }
                property := STRING // Must refer to a field in each data row. See definition of 'row' below.
                parsingtype := "int"|"double"|"string"
    
    data := [ row ]
        row := { id, label, ... }
            id := STRING
            label := STRING
            ... := STRING // Node and edge properties. Ignored by most components if not specified as node or edge properties in the metadata (see above).        
`    


h2. Activity Streams Format (.AS)
h3. Format for activity log data. 
The workbench adopts the Activity Streams specification.
http://activitystrea.ms/