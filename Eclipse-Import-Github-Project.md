#### Import Github Project

In your workspace, choose:
<br>
File->Import...->Git/Projects From Git and hit `next`
<br>
Clone uri
<br>
In Location/URI, put github clone URL
<br>
Choose branches
<br>
Place the project folder in your workspace to avoid references problems.
<br>
Import existing projects
<br>
Select accu folder and `finish`

***

To Run:
<br>
Right Click accu project and choose: Run As->Android Application

***

If you cannot choose your device, please restart adb server with root permissions, in a terminal on your Androidsdk/platform-tools folder:
<br>
`./adb kill-server`
<br>
`sudo ./adb start-server`

***