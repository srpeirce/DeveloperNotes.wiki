# Kestrel

Kestrel is a web server, very light weight and fast.

We still need IIS/NGINX/etc. to act as a reverse proxy when we deploy to an environment...this just forwards the requests to kestrel.

This means we don't need environment specific config in kestrel, kestrel works cross platform.

> Note: You can use other web servers in dotnet core...I think there is a windows specific one and probably some others...

![Kestrel](Kestrel.png)