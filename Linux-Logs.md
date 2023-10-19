[Linux Logs.docx](https://github.com/Michaelfoop/SyssyClass/files/13044182/Linux.Logs.docx)

1. Bash is kind of like a command line that when it has a bunch of commands, it will start to use them. I used a command called "intruder.bash" and used it to read helloworld.html 5 times. I'm sure it can be used for many other things too, rather than just reading web page files

2. Curl is a tool that is used to search for a specific file and read it. I used curl 5 times in intruder.bash and it read the file 5 times. I'm sure it can be used for more than just reading specific things

3. Apache2 logs are on terminal and I literally have no idea what they record. If I had to guess it probably has to do with my IP address. It may also have to do with helloworld.html, but I do not have a clue

4. Scripting bash can search for specific Apache2 logs if we can't find them. Like I previously mentioned, I made intruder.bash read the file behind helloworld.html 5 times and run it and it did. bash can also probably be used for looking into other types of files

5. There are a lot of open source apache log tools. Some of the best recommended ones are Graylog, Nagios, and Elastic Stack. Graylog was started in Germany in 2011 and is designed to be a centralized log management system that receives data streams from various servers and allows you to analyze any information quickly. Nagios started back in 1999 and has evolved into one of the most reliable open source tools for managing log data and can integrate with servers running Microsoft Windows, Linux, or Unix. Elastic Stack, or "Elk Stack", is a very popular open source tool used by many organizations that need to sift through large sets of data and make sense of their system logs