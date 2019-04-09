## Where do I start?

Please use the wiki pages listed on the right side.
Here are a few pointers:

- What are [DNS Rebinding Attacks](How-Do-DNS-Rebinding-Attacks-Work%3F)?
- [Setup Singularity](Setup-and-Installation)
- Description of existing [Payloads](Payloads) and how to write your own

## What is Singularity of Origin?

`Singularity of Origin` is a tool to perform [DNS rebinding](https://en.wikipedia.org/wiki/DNS_rebinding) attacks. It includes the necessary components to rebind the IP address of the attack server DNS name to the target machine's IP address and to serve attack payloads to exploit vulnerable software on the target machine. 

It also ships with sample payloads to exploit several vulnerable software versions, from the simple capture of a home page to performing remote code execution. It aims at providing a framework to facilitate the exploitation of software vulnerable to DNS rebinding attacks and to raise awareness on how they work and how to protect from them.

## Disclaimer

This tool was built with the purpose of showing the concept of DNS rebinding.
This software should not be used for illegal activity.
The authors are not responsible for its use.
Only use this tool to attack systems for which you have permission to.
