## Security Policy
A security policy is one or more documents that outline the laws and regulations governing network and computer security. One of the biggest threats to businesses today is the use of noncompliant systems or systems that do not adhere to security policy guidelines. IT security policies are necessary in some industries, including government, healthcare, and education.  

**Physical access** - describes who is allowed into buildings, what part of the building, and badge or key control.  
**Antivirus** - states whether antivirus software is required on every system, possibly what product is used.  
**Acceptable use** - aka AUP, acceptable use policy. Defines who has access to and what level of usage is appropriate for.  
**Password** - guidelines for protecting passwords such as not writing them down, a timeline for changing password, the number of characters required, and processes for forgotten passwords.  
**Email usage** - defines who owns the email because it resides on a company server, how long email is stored, proper usage of email, and when it is backed up.  
**Remove access** - contains statements relevant to who is allowed, types of remote access permitted, company resources that can be accessed remotely, the process to obtain desired rights and access, and what type of security level is required.  
**Emergency procedures** - details what to do when something is missing and the steps to take if a natural disaster such as a hurricane occurs.  

User profiles are used to execute several corporate security rules. Mandatory specifications, such as password length and password change frequency, are established and enforced inside each profile. Even though not every business has a written security policy, this chapter makes references to some aspects of security policies in several places. Many implementations are based on the computer and network security policies of a specific firm, whether such policies are documented or just recognized industry standards.  

## Physical Security
Modern physical security includes door locks, cipher locks, keys, guards, and fences. Electromagnetic key cards are apart of the worlds upcoming security. These key cards, door readers, and software is being created which control and monitor a variety of systems.  
Electronic key cards have many benefits, like:  
- easy to program and revoke compared to issuing a key and getting it back from a dismissed employee.
- data is stored in a database instead of on a checkout form
- access to information like who entered a room and wat what time can be logged and monitored
- more layers of a control can be exercised with key cards
- when keys are issued and one is lost, the lock must be rekeyed and new keys is given. With electronic key cards, if one is lost the old card is deactivated and a new one is issued.  

**Tailgating** - the practice of an unauthorized person entering behind an authorized person.

Other types of electronic devices:  
- Smart card
- Key fob
- Radio frequency ID
- Security token
- RSA security token
- Locked doors
- ID badge
- Entry control roster
- TPM
- Computer cage
- Cable lock
- Mantrap
- Privacy filter
- Password security
- Tracking module

## Security Threats and Vulnerabilities
There are multiple types of security threats and vulnerabilities that exist. A lot seem to fall in multiple categories because of multiple threats.  
**Malware** - software code that is designed to damage a computer system, either by lockup, slowness, application crash, or run incorrectly.

Common types of malware:
- Spyware
- Virus
- Worm
- Trojan
- Rootkit
- Ransomware

### Social Engineering
Social engineering is a method for coercing people into disclosing information, such as their own private information or business secrets. In addition to using computers, social engineering may also be carried out via the phone, online, or by mail.

### Phishing
 Phishing is a type of social engineering that attempts to get personal information, and it comes through email from a company that appears legitimate. Phishing emails target ATM/debit or credit card numbers and PINs, Social Security numbers, bank account numbers, Internet banking login IDs and passwords, email addresses, security information such as a mother’s maiden name, full name, home address, or phone number. A type of phishing is "spear phishing", which is a targeted method of phishing in which the attacker knows some information about you. The first part of the message may include your name, the body may reference someone you know or appear to be from a legitimate company you do business with.

### Security Attacks
Attacks can come from either outside or within a corporate network.  
Types of attacks:  
**Access** - frequently uses multiple dictionaries including foreign ones to gain access to accounts, databases, servers, and/or network devices.  
**Backdoor** - also known as trapdoor, a planted program that executes to bypass security and/or authentication.  
**Botnet** - software that spreads from device to device that has been hacked and under control of someone else.  
**Brute force** - repeated attempts to check all possible key combinations to gain access to a network.  
**DoS** - denial of service, a string of data/messages sent to overload a particular firewall, router, switch, server, access point, or computer in attempt to deny service to other network devices.  
**DDoS** - distributed denial of service, a group of infected computers attack a single network device by flooding the network with traffic.  
**MitM** - Man-in-the-middle, a technique in which a hacker inserts a device between a sender and a receiver so this device can receive the intended traffic.  
**Reconnaissance** - attempts to gather information about the network before launching another type of attack.  
**Replay** - a valid network message or certificate is resent, usually in an attempt to gain logon procedures.  
**Smurf** - uses internet control message protocol to ping a large amount of network traffic at a specific device to deny that device network access, ping a nonexistent device to generate network traffic.  
**Spoofing** - sending an Ethernet frame with a fake source MAC address to trick other devices to send traffic to a rogue device.  

## Share Permissions
You can share a folder with another person by right clicking the folder name and click _Share_, then type the name of the person and click _Add_. Shared folder permissions are only accessed across a network. This share does not prevent someone sitting at the computer from accessing files and folders. A maximum of 20 users can simultaneously use the same shared folder. Giving people access to an entire drive or building when they just need access to a particular folder or room puts the entire hard drive or company at risk.

## NTFS Permissions
Additional security protection is available through Windows. To share a folder with NFTS permission, find the folder and right click it then choose _Properties_, then click the _Security_ tab.  
With the NFTS Permissions you gain access to more options;
- Full Control - users can do anything in the files and folder.  
- Modify - users can list items in a folder, read data, and write data, but they cannot delete subfolders and files cannot take ownership.
- Read & Execute - users can list and read files, but cannot change or delete the file or create new files.
- List Folder Contents - user can only look inside a folder
- Read - Users can display a folder and subfolder attributes and permissions as well as look at a particular file
- Write - Users can add files or folders, change attributes for the folder, and add or append to data in a file.  
**Inherited permissions** - permission that are propagated from what Microsoft calls a parent object.

## Protecting the Operating System and Data
Here are some tips to ensure that your operating system and data is protected:  
- Use the NTFS file system
- Ensure that operating system and application service packs and updates are applied regularly.
- Have an alternative boot source.
- Install antivirus software.
- Encrypt data that needs to be protected.

### Backups
Making a backup of the operating system and data is one preventive maintenance step for hard drives that is frequently ignored. The majority of people are unaware that the data stored on any computer is its most crucial component. Hardware can be replaced, but not data. Back up your data routinely. Have a maintenance schedule that you advise users to follow. While regular data is often protected by a monthly backup, important data should be backed up daily or frequently. The frequency of backups depends on the sensitivity and significance of the data.

***

**Why would a door lock be problematic to maintain for Skiff 100? Which three physical security controls would you recommend be implemented to protect Skiff 100 if the card access that you currently have was not an option?**
A door lock would be a problem because there are so many people that need to access Skiff 100. Meaning, Champlain would have to issue a key to all those people, instead why not just make a keycard so it's easier to get in. If someone lost their key then Champlain would have to rekey the lock and give a new key to every person. With a keycard they can just deactivate the old keycard and give them a new one.  
**Which form of multifactor authentication could be implemented on Skiff 100 computers to prevent someone from being able to login if they stole credentials? Why did you choose those options?** A keycard with access only to people who are in a certain major. If you are not majoring in something remotely close then why would you need to access Skiff 100?