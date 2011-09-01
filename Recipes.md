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