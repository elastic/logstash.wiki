When you develop Logstash inputs, outputs, codecs or filters on Windows there are a few things you need to be aware of. You cannot build packages or run tests against the codebase on Windows without these additional steps.

## Prerequisites
To get everything running on Windows, you need to download a few tools.

- [WGet](http://eternallybored.org/misc/wget/)
- [GNU Make for Windows \(pololu2\)](https://github.com/pololu/make/releases/tag/3.82-pololu2)
- [JRuby 1.7.11](http://jruby.org/files/downloads/1.7.11/index.html)

Especially the custom version of Make for Windows is important, as other versions of Make (3.82 especially) have problems working with a PATH variable that contains parentheses such as C:\program files (x86)

# Setting up your environment
1. Clone the repository from Github to a folder on your system
2. Download the JRuby runtime jar and put it in the <logstash source folder>\vendor\jar folder
3. Download the tools to a separate folder
4. Make sure that the folder containing the tools is in your path, before any of the cygwin tools that you may be using on your system. As you need to make sure that the custom make tool is found before, the standard one offered by cygwin and other environments.

