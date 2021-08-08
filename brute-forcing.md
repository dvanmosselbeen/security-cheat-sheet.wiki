# Brute-Forcing

Brute-forcing can be done in different methods, with different tools, depending on the situation and the needs.

## Online Brute-Forcing

Brute-Force online services. With online services, we mean attacking the server in "live mode". Feeding him with some passwords until he accepts some password. You probably need to know some username, some user account to start with. If not, go back to the Information Gathering process.

You need to keep in mind if the service on the server is protected. If failed login attempts aren't blocked. If not, and you have a username or some hints, then you can go.

### FTP

...

### SMB

...

### SSH

```commandline
hydra -t 16 -l pollinate -P /usr/share/wordlists/rockyou.txt -vV <IP> ssh
```

### Web App Login Form

For this, you probably first want to make use of `Burp Suite` tool. To figure out how the username and password are transmitted to the web server. And also to see what error message you get if the credentials aren't accepted. You also need to know a user name.

Maybe a good source could be this: https://github.com/dvanmosselbeen/TryHackMe_writeups/tree/main/hydra#post-web-form

```commandline
hydra -l <USERNAME> -P /usr/share/wordlists/rockyou.txt <IP> http-post-form "/login:username=^USER^&password=^PASS^:Your username or password is incorrect." -V
```

## Offline Brute-Forcing

Brute-force offline services

### Hashes

...

### Linux passwords

...

### Windows passwords

...
