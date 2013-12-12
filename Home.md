# **Catholic Education South Australia User-Identifcation RADIUS Script: PS Edition**

## **What's New**
### VERSION 5.6 SHARE THE LOVE

In the wake of some hiccups relating to XML API postings directly to the firewall, CESANet have developed and implemented a means of proxying, spooling and queuing these events to ensure that no mappings are lost in these circumstances. This also has the added benefit of giving CEFilter administrators visibility over the posts. As such, the script now supports the ability to post to this proxy service.

### VERSION 5.2 WHY CAN'T I HOLD ALL THESE LEASES?

![Why can't I hold all these leases?](https://i.canvasugc.com/ugc/original/3bad6e4193c75be075d98d3abb0d709e0711fd82.png)

One of the greatest challenges in deploying a web filtering solution to a network the size of CESANet is the variety of configurations and environments that exist across our sites, and as always, we strive to provide effective, efficient solutions regardless of this variety. Version 5.2 of CESANet's UID RADIUS Script for CEFilter is aimed directly at addressing some very specific scenarios that have been observed in some sites across our system, wherein a single client MAC address has 2 leases in DHCP - previously, the script used a first-match only approach to submission, however with version 5.2, a single trigger will submit any IPs leased for the triggering MAC address. Furthermore, the functionality has been added to query multiple DHCP servers, such that sites that have implemented or wish to implement such a design will still experience the seamless mapping of 802.1x authenicated users without having to make any alterations to accomodate this. With these changes, we hope to further extend the range of environments that the UID RADIUS Script for CEFilter can be used in, along with the BYOD-goodness it brings!

### VERSION 5.1b - AGENTS? WHERE WE'RE GOING WE DON'T NEED AGENTS

In the latest code release for CEFilter, a feature was introduced that enabled a method of passing User-ID mappings directly to the device, rather than through the medium of the server-installed software agent. CESANet actively promotes and recommends this method of user-id enumeration, as it provides additional fault tolerance by not requiring extraneous software installed on the site's server and quicker user mappings, in addition to a simplified initial setup and lower maintenance overheads. In the latest iteration of the CEFilter UID RADIUS script we have added support for these "agentless" setups.

### VERSION 5.0 - OMGWTFDHCP

As the rollout of CEFilter to CESANet sites continues to press inexorably onwards, so too are we pursuing our commitment to ensuring this solution best addresses the challenges presented to these sites. One of these challenges has been centered firmly around the idea of user-authentication for 802.1x networks, wherein our scripted solution has been continually evolving to ensure that end-users attain the smoothest integration with CEFilter possible. 

With this goal in mind, a number of alterations have been made to improve the way our User-ID authentication script functions. With our prior implementation, sites were required to send RADIUS accounting data to their sites NPS servers, which was in turn processed by the script, with the relevant details passed to the User-ID Agent to enumerate users. Whilst this presented a means of achieving the outcome we desired, it also came with some shortcomings – latency was introduced as the size of the RADIUS accounting logs grew, the logs themselves occupied server space, users had the potential to be “missed” if the script executed before the log was written to. In order to optimise the script to reduce these limitations, we have rethought the means by which we obtain the necessary data for a user-mapping – and in the newest version, we have successfully rebuilt the script to query DHCP leases, which allows for quick, accurate execution.

## **Purpose**

The CESA UID RADIUS script is a means of enumerating 802.1x authorised users to the Palo-Alto Networks User-ID Agent such that the appropriate filtering policies are applied automatically, allowing for a seamless user-experience with CEFilter. 

## **Prerequisites**

* At least 1 Windows server running IAS/NPS
* The server running the Palo-Alto User-ID Agent must have IP connectivity
* The Palo-Alto User-ID Agent must have the User-ID XML API enabled
* As a convention, the script should be stored in a DFS share for replication purposes ie %domainname%\scripts\
* The script needs to be configured to trigger on a Windows Event 6272
* The User-ID timeout set in the Palo-Alto User ID Agent must be less than the session timeout on the wireless controller
* Task must be configured to run under the designated sync account for the content filter at sites
* Said account must be granted log on as service, log on as batch job rights, in addition to full permissions to read, write and modify to the installation directory of the Palo-Alto User ID Agent, and additionally be a member of the "DHCP Users" builtin group in Active Directory
* The ignore_user_list and UIDConfig.xml must be present in the installation directory of the Palo-Alto User ID Agent, and customised to the sites configuration as per the samples in this repository
* The scheduled task should be configured to queue new instances should the task be running when a new instance is called, and modified to fit the template provided in this repository
* (Optional) If not using DHCP lease query functionality, RADIUS accounting information being sent to aforementioned server(s)

# **Installation**
1. Pull the files [uid-radius-script.ps1](https://github.com/cesanetwan/uid-radius-script-ps/blob/master/uid-radius-script.ps1) and [UIDConfig.xml](https://github.com/cesanetwan/uid-radius-script-ps/blob/master/UIDConfig.xml) from this repository.
2. Copy the .vbs file to your sites DFS share (%domainname%\scripts\) and the configuration .xml to your Palo-Alto User-ID Agents install path (by default, C:\Program Files (x86)\Palo-Alto Networks\User-ID Agent\)
3. Edit UIDConfig.xml to reflect your sites details (details for sites WLCs, domain, etc). Please ensure the domain is typed in capital letters, as this distinguishes 802.1x authenticated logins from domain logins in the Agent.
4. Create a scheduled task to trigger on Windows Event 6272 (the easiest way to achieve this is to find a 6272 event in the Windows Event Viewer, right click it and select "Attach Task to Event").
5. Once created, go to the properties of the event, alter it to run under the content filter sync account at your site, with highest privileges, whether the user is logged in or not, and to queue new instances if called concurrently.
6. Export the task to XML.
7. Edit the tasks XML to reflect the example XML ([User-ID Script.xml](https://github.com/cesanetwan/uid-radius-script-ps/blob/master/User-ID%20Script.xml)) in this repository - particularly the ValueQueries, Command and Arguments attributes.
8. Delete the original task, and import the modified XML
9. Enable the task
10. You should then see 802.1x authenticated users appearing in the User-ID Agent

# **Support**

Should you experience any difficulty with the above, or have any queries/site specific issues, please contact the CESANet WAN Support Team, who will be happy to provide assistance in this matter.