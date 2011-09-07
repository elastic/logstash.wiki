## log4j
My personal favorite: Multiline for log4j

    filter {
      multiline {
        type => "log4j"
        pattern => "^20"
        negate => true
        what => "previous"
      }
    }

This is cheating which should last until 2099 as it looks for lines beginning with 20 (e.g. 2000 - 2099).  If the line doesn't start with 20 it is part of a stack trace and is appended to the previous line.

Here are the associated grok lines for log4j (defaults): http://pastebin.com/n8DuaMeQ
Sorry, they don't paste well here.  Too many escapes.

## ColdFusion Recipe

This recipe is a rough draft for a CF 8 environment, though I believe it works just fine for v9.
Take note that there are two different log formats we need to deal with: cfserver.log, and the rest.

An issue found with cfserver.log parsing is that it will use two different timestamp formats.
This is the reason for CFSEVERTIME's OR logic.

I have not verified whether if the date filter is functioning as intended.

I am using the monolithic JAR in this example, and we must specify a patterns_dir with our grok filters to include the custom patterns.

/etc/logstash/patterns/cfusion:
<pre>
CFTIME %{QS:date},%{QS:time}
CFSERVERTIME %{TIMESTAMP_ISO8601:timestamp}|(%{MONTHNUM:month}/%{MONTHDAY:day} %{TIME:time})

CFUSION %{QS:severity},%{QS:threadid},%{CFTIME},%{QS:application}?,%{QS:message}
CFSERVER %{CFSERVERTIME} %{WORD:severity} %{DATA:application} %{GREEDYDATA:message}
</pre>

/etc/logstash/collector.conf
<pre>
  grok {
    type => "cfusion"
    patterns_dir => "/etc/logstash/patterns"
    pattern => "%{CFUSION}"
  }
  multiline {
    type => "cfusion"
    pattern => "^\".*$"
    negate => true
    what => "previous"
  }
  date {
    type => "cfusion"
    CFTIME => "\"MM/dd/YY\",\"HH:mm:ss\""
  }
  grok {
    type => "cfserver"
    patterns_dir => "/etc/logstash/patterns"
    pattern => "%{CFSERVER}"
  }
  multiline {
    type => "cfserver"
    pattern => "^(([0-9]+-(?:0?[1-9]|1[0-2])-(?:3[01]|[1-2]?[0-9]|0?[1-9]))|((?:0?[1-9]|1[0-2])/(?:3[01]|[1-2]?[0-9]|0?[1-9]))).*$"
    negate => true
    what => "previous"
  }
</pre>

More to come!