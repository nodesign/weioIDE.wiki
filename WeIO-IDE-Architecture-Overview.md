# Two servers, http & ws
WeIO IDE has two servers, http for all html contents and websocket server for backend communication.

[WeIO Websocket Server](https://github.com/nodesign/weioIDE/blob/master/server/serverWs.js) has special dedicated [Configuration file](https://github.com/nodesign/weioIDE/blob/master/server/weioConfig.json) that is used to distribute good port addresses and point to good folders. 

Configuration file [points](https://github.com/nodesign/weioIDE/blob/master/server/weioConfig.json#L3) to root directory where all projects are stored. It's extremely useful to have one directory to store all your projects. That way it's easier to make updates specially if your projects are in embedded electronics.
 
Client will never know for absolute path of your projects. ONLY server knows for absolute path. Client only operates with relative addresses. This approach simplifies development and avoids security issues.