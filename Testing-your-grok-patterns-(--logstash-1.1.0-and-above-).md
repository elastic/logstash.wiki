```
input {
  file {
    path => "/var/log/netscaler/tomcat/tomcat-csd-deu-1_promutuel_local.log"
    type => "examplehttp"
  }
}
filter {
  grok {
    type => "examplehttp"
    match => [ "message", "%{WORD:date} %{WORD:time} %{IP:remoteIP} %{IP:serverIP} %{NUMBER:serverPort} %{WORD:method} %{URIPATH:request} %{NUMBER:status} %{NUMBER:timeTaken} %{URIPARAM:param}" ]
  }
}
output {
  # Print each event to stdout.
  stdout {
    # Enabling 'debug' on the stdout output will make logstash pretty-print the
    # entire event as something similar to a JSON representation.
    debug => true
  }
}
```