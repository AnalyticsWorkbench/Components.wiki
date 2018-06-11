``` json
{
  "metadata":{
    "title":"most_frequent_associations.csv",
    "description":"Most frequent associations between terms",
    "datalinks":["0.json"],
    "properties":[
      {"property":"CSCL_activity","parsingtype":"string"},
      {"property":"CSCL_context","parsingtype":"string"},
      {"property":"CSCL_method","parsingtype":"string"},
      {"property":"id","parsingtype":"string"},
      {"property":"label","parsingtype":"string"}
    ]
  },
  "data":[
    {"id":"1","CSCL_method":"interaction_pattern,correlation,questionnaire","":"degree_centrality","CSCL_activity":"groupwork,interaction,help","CSCL_context":"course,message,class","label":"Label 1"},
    {"id":"2","CSCL_method":"content_analysis,interaction_pattern,correlation","":"centralization","CSCL_activity":"groupwork,interaction,communication","CSCL_context":"course,message,class","label":"Label 2"},
    {"id":"3","CSCL_method":"correlation,content_analysis,interaction_pattern","":"centrality","CSCL_activity":"groupwork,interaction,help","CSCL_context":"course,message,class","label":"Label 3"},
    {"id":"4","CSCL_method":"correlation,content_analysis,interaction_pattern","":"density","CSCL_activity":"groupwork,interaction,communication","CSCL_context":"course,message,class","label":"Label 4"}
  ]
}
```