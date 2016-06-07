I am trying to install Octoprint on a fresh copy of the full version of Jessie. The instructions were followed word for word. Still Im getting this error and dont have any idea on where to start.

pi@printrbox:~ $ octoprint
2016-06-06 20:44:46,825 - octoprint.server - INFO - Starting OctoPrint 1.2.11 (master branch)
2016-06-06 20:44:46,842 - octoprint.server - ERROR - Uncaught exception
Traceback (most recent call last):
  File "/usr/local/bin/octoprint", line 9, in <module>
    load_entry_point('OctoPrint==1.2.11', 'console_scripts', 'octoprint')()
  File "/usr/local/lib/python2.7/dist-packages/OctoPrint-1.2.11-py2.7.egg/octoprint/__init__.py", line 81, in main
    octoprint.run()
  File "/usr/local/lib/python2.7/dist-packages/OctoPrint-1.2.11-py2.7.egg/octoprint/server/__init__.py", line 185, in run
    self._start_intermediary_server(s)
  File "/usr/local/lib/python2.7/dist-packages/OctoPrint-1.2.11-py2.7.egg/octoprint/server/__init__.py", line 1150, in _start_intermediary_server
    self._intermediary_server = BaseHTTPServer.HTTPServer((host, port), lambda *args, **kwargs: IntermediaryServerHandler(rules, *args, **kwargs))
  File "/usr/lib/python2.7/SocketServer.py", line 420, in __init__
    self.server_bind()
  File "/usr/lib/python2.7/BaseHTTPServer.py", line 108, in server_bind
    SocketServer.TCPServer.server_bind(self)
  File "/usr/lib/python2.7/SocketServer.py", line 434, in server_bind
    self.socket.bind(self.server_address)
  File "/usr/lib/python2.7/socket.py", line 224, in meth
    return getattr(self._sock,name)(*args)
error: [Errno 98] Address already in use