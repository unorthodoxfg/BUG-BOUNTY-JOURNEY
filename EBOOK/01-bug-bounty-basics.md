# Chapter 1: Bug Bounty Basics

## Overview

Introduces vulnerabilities and bug bounty programs, then covers the foundations needed to understand how web applications communicate.

## Topics

- What vulnerabilities and bug bounties are
- The roles of clients and servers
- How the internet works
- HTTP requests, responses, and methods
- Why HTTP is considered stateless

## Navigation

- [Back to overview](overview.md)
- Next: [Open Redirect](02-open-redirect.md)

## Notes

-- Vulnerabilities and Bug Bounties --

Vulnerability : 
- a weakness in an application that allows a malicious person to perform some unpermitted action
- gain access to information they shouldn’t otherwise be allowed to access.
- vulnerabilities can result from attackers performing intended and unintended actions

**Example**

1. changing the ID of a record identifier
-  changing the ID of a record identifier to access
information you shouldn’t have access to is an example of an
unintended action.
-  Suppose a website allowed you to create a profile with your name,
email, birthday, and address. 
-  It would keep your information private
and share it only with your friends
- But if the website allowed anyone to
add you as a friend without your permission, this would be a
vulnerability. 
- Even though the site kept your information private from
non-friends, by allowing anyone to add you as a friend, anyone could
access your information
-  As you test a site, always consider how
someone could abuse existing functionality.

Bug Bounty : 
- reward a website or company gives to anyone who
ethically discovers a vulnerability and reports it to that website
-  examples of bounties include
cryptocurrencies, air miles, reward points, service credits, and so on.
- When a company offers bug bounties, it creates a program,the rules and framework
established by companies for people who want to test the company for
vulnerabilities

Vulnerability Disclosure Program (VDP) :
-  VDP does not offer payment
-  A VDP is just a way for ethical hackers to report
vulnerabilities to a company for that company to fix.

-- Client and Server --
- Your browser relies on the internet, which is a network of computers
that send messages to each other
- We call these messages packets
- Packets include the data you’re sending and information about where that data
is coming from and where it’s going
- Every computer on the internet has an address for sending packets to it
- some computers only
accept certain types of packets, and others only allow packets from a
restricted list of other computers
- It’s then up to the receiving computer
to determine what to do with the packets and how to respond

-- Client --
- computer initiating requests is typically referred to as the client
- regardless of whether the request is initiated by a browser, command
line, or so on

-- Server --
- refer to the websites and web applications
receiving the requests. 
- the concept is applicable to either clients or
servers, I refer to computers in general

- Because the internet can include any number of computers talking
to each other
- we need guidelines for how computers should
communicate over the internet
- This takes the form of Request for
Comment (RFC) documents, which define standards for how computers
should behave. 
- For example, the Hypertext Transfer Protocol (HTTP)
defines how your internet browser communicates with a remote server
using Internet Protocol (IP)
- In this scenario, both the client and server
must agree to implement the same standards so they can understand the
packets each is sending and receiving

-- What Happens When You visit a Website --

Step 1 : Extracting the Domain Name
- Once you enter http://www.google.com/, your browser determines the
domain name from the URL. 
- domain name identifies which website
you’re trying to visit and must adhere to specific rules as defined by
RFCs. 
- a domain name can only contain alphanumeric
characters and underscores
- The domain serves as one way to find the server’s
address

Step 2 : Resolving an IP Address
- your browser uses IP to look up
the IP address associated with the domain
-  every domain on the internet must resolve
to an IP address to work.
- Two types of IP addresses exist:
   1) Internet Protocol version 4 (IPv4)
    -  structured as four numbers connected by periods, and each number falls in a range
       from 0 to 255. 
   2) Internet Protocol version 6 (IPv6)
   -  newest version of the Internet Protocol
   -  designed to address the problem of available IPv4 addresses running
      out
   -  made up of eight groups of four hexadecimal
    digits separated by colons, but methods exist to shorten IPv6 addresses
- To look up an IP address using just the domain name, your
computer sends a request to Domain Name System (DNS) servers
- The DNS server you connect to would match
www.google.com to the IPv4 address 216.58.201.228 and send that back to
your computer
-  To learn more about a site’s IP address, you can use the
command dig A site.com from your terminal and replace site.com with
the site you’re looking up.

Step 3 : Establishing a TCP Connection
- the computer attempts to establish a Transmission Control Protocol
(TCP) connection with the IP address on port 80 because you visited a
site using http://
- protocol that defines how computers
communicate with each othe
- TCP provides two-way communication
so that message recipients can verify the information they receive and
nothing is lost in transmission.
- server you’re sending a request to might be running multiple
services 
- it uses ports to
identify specific processes to receive requests
- You can think of ports as a
server’s doors to the internet
- Without ports, services would have to
- This means
that we need another standard to define how services cooperate with
each other

-- example --
- port 80 is the standard port for sending and
receiving unencrypted HTTP requests
- common port is 443,
which is used for encrypted HTTPS requests.
- TCP
communication can happen on any port, depending on how an
administrator configures an application.
- You can establish your own TCP connection to a website on port 80
by opening your terminal and running nc <IP ADDRESS> 80.
- This line uses the Netcat utility nc command to create a network connection for
reading and writing messages.

Step 4 : Sending an HTTP Request
- if the connection
in step 3 is successful, your browser should prepare and send an HTTP
request,

➊ GET / HTTP/1.1
➋ Host: www.google.com
➌ Connection: keep-alive
➍ Accept: application/html, */*
➎ User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
(KHTML, like Gecko) Chrome/72.0.3626.109 Safari/537.36
Listing 1-1: Sending an HTTP request

- we’ve received an HTTP response with the status code 200 ➊
adhering to HTTP/1.1.
- status code is important because it
indicates how the server is responding
- defined by RFC, these
codes typically have three-digit numbers that begin with 2, 3, 4, or 5.
- Although there is no strict requirement for servers to use specific codes,
2xx codes typically indicate a request was successful

- Because there is no strict enforcement of how a server implements its
use of HTTP codes, you might see some applications respond with a
200
- even though the HTTP message body explains there was an
application error.
- HTTP message body is the text associated with a
request or response
- In this case, we’ve removed the content and
replaced it with --snip-- because of how big the response body from
Google is.
- This text in a response is usually the HTML for a web page
but could be JSON for an application programming interface, file
contents for a file download, and so on.

- The Content-Type header ➋ informs the browsers of the body’s
media type.
- The media type determines how a browser will render
body contents.
- browsers don’t always use the value returned from
an application; instead, browsers perform MIME sniffing, reading the
first bit of the body contents to determine the media type for
themselves.
- Applications can disable this browser behavior by including
the header X-Content-Type-Options: nosniff, which is not included in the
preceding example

