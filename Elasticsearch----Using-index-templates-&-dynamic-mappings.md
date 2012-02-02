**Why**  
To do interesting facet searches on your logs. [Facet search example](http://www.elasticsearch.org/blog/2011/05/13/data-visualization-with-elasticsearch-and-protovis.html)

**How**  

    curl -XPUT 'http://localhost:9200/_template/foo' -d '
    { 
      "template" : "logstash-*",
      "mappings" : { 
        "linux-syslog" : { 
          "dynamic_templates" : [
            { 
               "template_1" : { 
               "path_match" : "@fields.*",
               "match_mapping_type" : "string",
               "mapping" : { 
                 "type" : "string",
                 "index" : "not_analyzed"
               }
              }
             }
            ]
          }
        }
      }

**Explanation**  
We are PUTting a template (foo ) that will apply to all logstash-* indices. Change if you use a different convention for naming your indices. For the *root object type* - which is the type that you see in logstash ( for inputs, outputs ), in this example, linux-syslog, we are defining a *dynamic* template because these fields are not known beforehand and are dynamically mapped. This dynamic template (template_1) uses path_match to apply this to all @fields which you have structured using grok ( for eg., SYSLOGBASE, SYSLOGPROG etc. ), and are of type "string"  ( that's what the dynamic fields are set to by default ) set to be not analyzed. This enables you to do facet searches.  

The type is matches on is `linux-syslog`, but it can be applied to all mapping types by setting it to `_default_`.
