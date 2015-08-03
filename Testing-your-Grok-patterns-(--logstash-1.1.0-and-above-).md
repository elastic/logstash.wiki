Since grok was re-written in ruby, you can directly interact with grok objects from irb. In the following irb session, the environment is jruby-1.6.5 ( in 1.9 mode ) under rvm and jls-grok version 0.9.6. You'll first need to install the gem with "gem install jls-grok".

    alcy@ub1104:~$ irb
    jruby-1.6.5 :001 > require 'rubygems'
     => true
    jruby-1.6.5 :002 > require 'grok-pure'
     => true
    jruby-1.6.5 :003 > g = Grok.new
     => #<Grok:0x99176f @patterns={}, @logger=#<Cabin::Channel:0x1627c16 @data={}, @outputs=[#
     <Cabin::Outputs::StdlibLogger:0x666d83 @logger=#<Logger:0x9fd062 @logdev=#<Logger::LogDevice:0x29f93b 
      @shift_age=nil, @filename=nil, @dev=#<IO:0x1a998c7>, @mutex=#<Logger::LogDevice::LogDeviceMutex:0x16d4b50 
       @mon_count=0, @mon_mutex=#<Mutex:0x6b93c5>, @mon_owner=nil>, @shift_size=nil>, @formatter=nil, @progname=nil, 
       @default_formatter=#<Logger::Formatter:0xb28980 @datetime_format=nil>, @level=0>>], @level=:warn>>
    jruby-1.6.5 :004 > g.add_pattern("foo", ".*") # pattern name, and the regex
     => nil
    jruby-1.6.5 :005 > g.compile("%{foo}") # compile the named pattern
     => nil
    jruby-1.6.5 :006 > str = "some string"
     => "some string"
    jruby-1.6.5 :007 > g.match(str).captures # match str against pattern, and output the captures 
     => {"foo"=>["some string"]}
    jruby-1.6.5 :008 > g.add_patterns_from_file("/home/alcy/downloads/logstash/patterns/grok-patterns")
     => nil
    jruby-1.6.5 :009 > g.add_patterns_from_file("/home/alcy/downloads/logstash/patterns/linux-syslog")
     => nil
    jruby-1.6.5 :010 > g.compile("%{SYSLOGLINE}")
     => nil
    jruby-1.6.5 :011 > sample_syslog = "May 16 12:17:47 ub1104 ntpdate[704]: step time server 91.189.94.4 offset 0.003341 sec"
     => "May 16 12:17:47 ub1104 ntpdate[704]: step time server 91.189.94.4 offset 0.003341 sec"
    jruby-1.6.5 :011 > g.match(sample_syslog).captures
     => {"SYSLOGLINE"=>["May 16 12:17:47 ub1104 ntpdate[704]: step time server 91.189.94.4 offset 0.003341 sec"], 
     "SYSLOGBASE2"=>["May 16 12:17:47 ub1104 ntpdate[704]:"], 
     "SYSLOGTIMESTAMP:timestamp"=>["May 16 12:17:47"], "MONTH"=>["May"], "MONTHDAY"=>["16", nil], 
     "TIME"=>["12:17:47"], "HOUR"=>["12", nil, nil], "MINUTE"=>["17", nil, nil], "SECOND"=>["47", nil], 
     "TIMESTAMP_ISO8601:timestamp8601"=>[nil], "YEAR"=>[nil], "MONTHNUM"=>[nil], "ISO8601_TIMEZONE"=>[nil], 
     "SYSLOGFACILITY"=>[nil], "POSINT:facility"=>[nil], "POSINT:priority"=>[nil], "SYSLOGHOST:logsource"=>["ub1104"], 
     "IPORHOST"=>["ub1104"], "HOSTNAME"=>["ub1104"], "IP"=>[nil], "SYSLOGPROG"=>["ntpdate[704]"], "PROG:program"=>["ntpdate"], 
     "POSINT:pid"=>["704"], "GREEDYDATA:message"=>["step time server 91.189.94.4 offset 0.003341 sec"]}