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

Here are the associated grok lines for log4j (defaults):
    JBOSSLOG4J %{DATESTAMP:timestamp} %{WORD:priority} %{DATA:class}\ \[%{DATA:thread}\]\ \-\ %{GREEDYDATA:logmessage}
    WEBLOGICLOG4J %{DATESTAMP:timestamp}\ \[(?:\[%{WORD:threadstate}\]\ )%{DATA:thread}\] %{WORD:priority}\ %{DATA:class}\ \-\ %{GREEDYDATA:logmessage}