# MITM (Man In The Middle) Attacks

Man in the middle attacks are attacks where you are in between the victim and the destination. There are different methods to be the man in the middle.

Being in the middle allows you for example to sniff all the data and hopefully gather some interesting information.

## ARP Spoofing

Note that modern systems, or systems that are protected against arp spoof will detect arp spoofing, and even prevent this.

### arpspoof

Syntax:

```
arpspoof -i <interface> <victime> <router>
arpspoof -i <interface> <router> <victim>
```

    arpspoof -i eth0 -t 10.0.2.5 10.0.2.1

    arpspoof -i eth0 -t 10.0.2.1 10.2.5

## Network Tapping (TAP)

This consist at tapping with some hardware device on the network cable.
