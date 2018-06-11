# SGF example

`{`
  `"metadata":{`
    `"title":"cscl_unipartite.gml",`
    `"description":"Network:cscl_unipartite.gml",`
    `"directed":"false",`
    `"datalinks":["0.json"],`
    `"edgeproperties":[`
      `{"name":"Edge weight", "property":"weight", "parsingtype":"double"}`
    `],`
    `"nodeproperties":[`
      `{"name":"Node name", "property":"name", "parsingtype":"string"},`
      `{"name":"Node type", "property":"nodeType","parsingtype":"string"}`
    `]`
  `},`
  `"data":{`
    `"edges":[`
      `{"id":"1","weight":"28","source":"2","target":"0"},`
      `{"id":"2","weight":"78","source":"3","target":"1"},`
      `{"id":"3","weight":"48","source":"4","target":"2"},`
      `{"id":"4","weight":"21","source":"2","target":"3"},`
      `{"id":"5","weight":"16","source":"4","target":"3"}`
    `],`
    `"nodes":[`
      `{"id":"0","name":"collaborative_learning","label":"1","nodeType":"CSCL_activity"},`
      `{"id":"1","name":"collaboration","label":"2","nodeType":"CSCL_activity"},`
      `{"id":"2","name":"communication","label":"3","nodeType":"CSCL_activity"},`
      `{"id":"3","name":"course","label":"4","nodeType":"CSCL_context"},`
      `{"id":"4","name":"email","label":"5","nodeType":"CSCL_context"}`
    `]`
  `}`
`}`