# InformationGathering
Information Gathering Techiques

# To perform information gathering techniques

# AIM:

To perform information gathering techniques using kali linux 

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:
Open terminal/browser and try execute necessary commands/use url to perform information gathering

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified for information gathering:

Footprinting is a part of the reconnaissance process which is used for gathering possible information about a target computer system or network.
http://www.whois.com/whois website to get detailed information about a domain name information including its owner, its registrar, date of registration, expiry, name server, owner's contact information, etc.

## OUTPUT:

<img width="927" height="950" alt="image" src="https://github.com/user-attachments/assets/b569b299-c43e-415f-8dac-0033ef95e7c8" />


## Finding IP address:
ping command is available on Windows as well as on Linux OS. Following is the example to find out the IP address of facebook.com.

## output

<img width="1047" height="861" alt="image" src="https://github.com/user-attachments/assets/6a384360-a478-45c3-b2c9-699a2545a769" />



## Finding Hosting Company
get further detail by using ip2location.com website.

## output

<img width="1600" height="911" alt="WhatsApp Image 2026-08-05 at 10 25 44 PM" src="https://github.com/user-attachments/assets/d9b8f2b6-c84a-49a8-ba46-afbc0a587786" />


## History of the website:
## output
<img width="1228" height="815" alt="image" src="https://github.com/user-attachments/assets/814da371-c5ae-44a1-8468-5efbb7ed5528" />


https://web.archive.org/


# Webserver Fingerprinting:

## Netcat:
sudo nc example.com 80
GET / HTTP/1.1
Host: example.com



## nmap:
<img width="620" height="428" alt="image" src="https://github.com/user-attachments/assets/a9f5e648-a6d2-4be3-81cb-b8c7e864a30f" />

## output


## Whatweb

## output
<img width="626" height="142" alt="image" src="https://github.com/user-attachments/assets/3f763e0c-8d11-486e-bac8-52bae1073808" />


## httprint
### output




# Tracing the Location
TCP Traceroute:
sudo traceroute -T www.google.com
## output
<img width="637" height="327" alt="image" src="https://github.com/user-attachments/assets/e9ec4184-7d7d-4746-8b7e-5d826e298ec9" />


## UDP Traceroute:
sudo traceroute -U www.google.com
## output

<img width="637" height="327" alt="image" src="https://github.com/user-attachments/assets/012dd4c7-6303-4448-b764-6f0fb7ec3b3f" />


## ICMP Traceroute:
sudo traceroute  www.google.com
## output


<img width="637" height="327" alt="image" src="https://github.com/user-attachments/assets/5c1d5455-22a4-4c7e-abd2-2cfb684dca64" />




## RESULT:
The information gathering techniques tools/procedure were  identified successfully
