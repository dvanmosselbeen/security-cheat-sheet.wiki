# Network Discovery

Network discovery, enumeration, information gathering or whatever terms used to say that you need to get to know what hosts are available on your network and what ports they have open.

Information gathering is the most important process before hacking. By knowing, you will have different options on how to proceed the further actions.

## Network Ports

### nmap

Scanning for open ports depend on how of how well protected the target system is. And about how noisy you can or want to be. It is also wise to save the scan result. And when saving the scan results, better to save it in the 3 different formats (`.xml`, `.gnmap`, `.nmap`) with the option `-oA <filename>` (xml, grepable and normal). So that we can import the scan result in other frameworks such as `Metasploit` for example.

```commandline
sudo nmap -vv -p- -A -oA /tmp/nmap_scan <IP>
```

### zenmap

The Great Unexpected Idea, aka GUI for `nmap`. Ideal to use after a few beers. No screenshots, I was too drunken when writing this.

### Metasploit

Metasploit can also do port scanning. Or even use the XML port scan result of `nmap`:

See also: https://xapax.github.io/security/#recon/port_scanning/#metasploit

#### Metasploit port scan module

Initiate the Metasploit database and then run the console.

```
msfdb init
msfconsole
```

You can do different port scans with Matasploit. `search portscan` and it will show you the different `nmap` scan modules. For example, we will use this scan:

```commandline
use auxiliary/scanner/portscan/tcp
```

Once the module loaded, use `info` to see what variable you need to set up before launching the scan.
```
set INTERFACE eth0
set RHOSTS 192.168.0.0/24
set PORTS 1-65535
run
```  

**NB: The command `exploit` is an alias for `run`.**

Then you can use `hosts` and `services` commands to get your information.

You can also launch `nmap` with its parameters directly in the `msfconcole`.

#### Import a nmap scan into Matasploit

Importing a previous done nmap scan with the `-oA` parameter in nmap. Actually, 

```
db_import /tmp/nmap_scan.xml
```

### netdiscover

Not the best tool at all for network discovery. But the scan result is pretty fast. So here's a quick cheat sheet for it:

    netdiscover -i eth 0 -r 192.168.0.0/24

**IMPORTANT NOTE: `netdiscover` can not scan on a `tun0` (VPN) device!**

See `netdiscover --help` for more information.

## Scanning an FTP Server

...

## Scanning an Samba Server

```commandline
enum4linux -U -o <IP>
```

## Scanning a Web Server

* gobuster
* dirb
* dirbuster
