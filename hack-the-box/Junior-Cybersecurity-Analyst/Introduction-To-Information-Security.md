# Introduction to Information Security

## Principles of InfoSec 

InfoSec operates under a set of fundamental guiding principles.
Relevant not only to professionals but also individuals and entities interacting with information systems.
Absolutely crucial.

### 1. Confidentiality
 - Ensures accessibility of information to only to those authorized to have access

### 2. Integrity
- Maintains and assures the accuracy and completeness of data over its entire life cycle

### 3. Availability 
- Ensures that information is accessible to authorized users when needed

### 4. Non-repudiation
- Ensures that a party cannot deny the authenticity of their signature on a document or a sending of a message that they originated.

### 5. Authentication
- Verifies the identity of a user, process, or device.

### 6. Privacy
Focuses on the proper handling of sensitive personal information.


## Processes in Information Security
InfoSec involves a set of processes designed to protect an organization's data and InfoSys from unauth access, misuse, disclosure, destruction and disruption. Ensuring **confidentiality**, **integrity** and **availability** (the CIA Triad).

### 1. Risk Assessment
- Identifies and evaluates potential threats and vulnerabilities

### 2. Security Planning
- Develops strategies to address Identified risks

### 3. Implementation of Security Controls
- Puts security plans into action

### 4. Monitoring and Detection
- Continuously watches for security events and anomalies, uses tools like SIEM systems and intrusion detection systems.

### 5. Incident Response 
- Reacts to detected security incidents

### 6. Disaster Recovery
- Focuses on restoring systems and data after a major incident

### 7. Continuous Improvement
- Reviews and learns from security incidents and near-misses.


## Purpose of Information Security
The primary purposes include

- Protecting sensitive data from unauthorized access
- Ensures business continuity
- Maintains regulatory compliance
- Preserving brand reputation
- Safeguarding intellectual property
- Enabling secure digital transformation

### Tools in Information Security
InfoSec professionals use a wide array of tools. As a beginner in penetration testing, the following are very important.

#### Firewalls
- Control incoming and outgoing network traffic

#### Intrusion Detection/Prevention Systems (IDS/IPS)
- Monitor for and block suspicious activity

#### Security Information and Event Management (SIEM) systems
- Collect and analyze security event data

#### Vulnerability scanners
- Identify potential weaknesses in systems and applications

#### Penetration testing tools
- Simulate attacks to find vulnerabilities (e.g., Metasploit, Burp Suite)

#### Encryption tools
- Protect data confidentiality and integrity

#### Access control systems
- Manage user permissions and authentication

Security awareness training platforms
- Educate users about security best practices


For penetration testing specifically, you need be familiar with many tools and Operating Systems including but not limited to 

- Linux, Windows, MacOS
- Nmap: Network scanning and discovery
- Wireshark: Network protocol analysis
- Metasploit: Exploitation framework
- Burp Suite: Web application security testing
- John the Ripper: Password cracking

Ethical and legal implications of using these tools must be noted

# InfoSec Domains

## Network Security
Safeguards the data and devices on your network, ensuring their safety from external and internal threats.

It is a crucial component of information security.

Several key elements work together to form a comprehensive protection strategy, and may include:

### Firewalls
-  Act as barriers between trusted internal networks and untrusted external  networks, filtering traffic.

### Intrusion Detection and Prevention Systems (IDS/IPS)
- Monitor network traffic for suspicious activities and take automated actions to detect or block potential threats.

### Virtual Private Networks (VPNs)
- Provide secure, encrypted connections over public networks, ensuring data privacy and integrity during transmission. (e.g Global Protect VPN as we use at UKZN).

### Access control mechanisms
- Includes authentication and authorization protocols to ensure only legitimate users can access network resources. e.g Login credentials and 2FA to access the *Learn* page.

### Encryption technologies
- Protect sensetive data both in transit and at rest, rendering it unreadable to unauthorized parties.



Diligent mail carrier analogy, safeguarding the CIA triad, confidentiality, integrity and availability.

- Uniform + ID badge = Authentication mechanisms
- Locked mailbag = Firewall
- Carrier's vigilant eye = IDS/IPS
- Secure courier services for highly confidential documents = VPNs
- Use of tamper-evident seals = Encryption technologies

Cybersecurity threats can range from finacially motivated attacks, such as ransomware and data theft, to state-sponsored espionage and hackivism. Potential consequences can be extremely severe. Plus increasing adoption of cloud computing, IoT devices and remote work arrangements significantly expands the attack surface for potential threats.


### Responsibility
Typically falls under the purview of an organization's IT department, specifically the network security team. Often led by a **Network Security Manager** who reports to the **Chief Information Security Officer (CISO)**. 



## Application Security
A critical component of information security and often a significant factor in breaches if not properly implemented. Focuses on protecting software applications from external threats throughout their entire lifecycle. Encompasses a wide range of tools and methodologies.

Primary goal is to ensure that applications are developed, deployed and maintained in a manner that preserves **confidentiality**, **integrity** and **availability** (CIA Triad).

It begins at the earliest stage of the software development lifecycle and continues. It involves a combination of secure coding practices, rigorous test procedures and the implementation of various security controls. Developers play a role by writing code that adheres to security practices and is resistant to common vulnerabilities such as SQL injection, cross-site scripting (XSS), and buffer overflows.

House design analogy : Pseudo-code

### Pseudo-Software-Application

#### 1. Start Building the House (Develop the App)
- Locks on doors and windows = Authentication
- Strong walls and materials = Solid code
- Waterproof roof = Encrypted data

#### 2. Inspect the House for Weak Spots (Test for Vulnerabilities)
- Test if locks are working = Penetration testing
- Look for cracks in walls = Check for code bugs and weak spots
- Test roof with water to ensure it doesn't leak during a storm

#### 3. Keep the House Safe Over Time (Ongoing Security Monitoring)
- Install security cameras = Monitoring the app regularly
- Fix cracks and replace broken locks = Regular updates to fix vulnerabilites or bugs

if the test_if_locks_are_working() process goes wrong, e.g checker skips testing a door, it leaves a vulnerable entry point.

**Security by Design** - An approach where security is not built on to the app after the fact, but rather into it *ab initio*.
However, security doesn't stop at the app's code.

When creating an app, developers think about security from the planning stage, this can include:

-  Threat modeling: Like imagining the ways someone might break into the house
- Secure code reviews: Checking for weak spots
- Servers and databases: If these are vulnurable, so is the whole app
- Authentication and authorization: Like high-quality locks, authentication ensures that only the right people get in, authorization ensures that they can only access data they're allowed to


### Application Security Responsibility
Typically falls to several distinct roles within an organisation
- **App developers**: writing secure code an implementing security features
- **Security architects**: Design overall structure of application and supporting infrastructure
- **IT Ops teams**: Maintain security of the production environment where applications run
- **Application Security Manager / CISO**: Setting application security policies, ensuring compliance with relevant security standards and regulations.

Testing the security of an application is also crucial, often done by specialized security or penetration testers, using a variety of tools. It is not a one-time effort, but an ongoing process, as new vulnurabilities and attack techniques are constantly emerging.


## Operational Security
Often abbreviated as OpSec, is a crucial part of an organization's overall security strategy. It encompasses the processes, practices and decisions related to handling and protecting data assets throughout their lifecycle. The primary goal of OpSec is to maintain a secure environment for an organization's day-to-day operations, ensuring that information remains Confidential, Intact and Available only to authorized individuals.

The birthday party analogy
- You're planning a big birthday party and have precious items that you don't want to get lost/damaged during the event. OpSec is like the plan you put in place to keep these valuables safe as the party goes on.

This is the process:

### 1. Assets Identification
- First figure out which items are the most important to protect, these are your **critical information assets**

### 2. Threat Identification
- You think about what could go wrong, e.g. could some one knock over your gaming console, or wander into your room and misplace your jewellery.

### 3. Vulnurability Identification
- Take action to prevent identified threat from materializing, e.g restricting access to certain areas of the house, or keeping an eye on guests who get close to the prized possessions. Measures like passwords, security badges, or surveillance cameras.

### 4. Access Control
- Very important. Deciding who gets to enter your room or handle specific iteams, maybe your trusted best friend. Companies use OpSec to determine who can access sensitive data.

### 5. Monitoring
- During the party, you stay alert. If guests wander into areas they shouldn't, adjust your plan, maybe you close doors and politely request them to stay in common areas. OpSec is similar, it's a continuous process that adapts to new threats and adapts to keep everything secure.


One of the key aspects, as mentioned, is access control. Determining who should have access to what. It includes the implementation of authentication mechanisms, such as multi-factor authentication, as well as authorization systems (to ensure that users can only access information and systems that they need for their roles). Regular audits of access rights are also crucial, ensuring that permissions that are no longer required are revoked.

Another important component is **asset management**, specifically the maintaining of an up-to-date inventory of all information assets, including hardware, software and data. Understanding what assets exist, where, and their importance to the organization is crucial for implementing appropriate security measures.

**Change management** is also a significant part of OpSec. Organizations frequently need to implement changes to their systems and processes. With OpSec, you ensure that these changes are made in a controlled manner with proper testing and approval processes in place. This helps prevent unintended security vulnerabilitie from being introduced during updates or modifications to systems.

Finally, this brings us to **security awareness training**, crucial in ensuring that all employees understand their role in maintaining the security of their organization. This includes educating staff about phishing attacks, the importance of strong passwords, and the proper handling of software information.

### OpSec Responsibiliy
Typically falls on the Information Security team, led by the CISO, who works closely with other departments such as IT, HR, and Legal to ensure that security measures are aligned with business needs and regulatory requirements, or an equivalent role.

It is however important that OpSec is not solely the responsibility of the security team, as it requires cooperation and commitment from all levels of the organization, from front-line employees to top-level executives.

Testing of Operational Security measures is often carried out my internal teams or external consultants specializing in penetration testing and security assessments. These test help identify weaknesses in the organization's security posture, allowing for improvements to be made before real attackers can exploit vulnurabilities. Penetration testers may attempt to bypass access controls, exploit misconfigurations, or use social engineering tactics to test the effectiveness of OpSec measures.


## Disaster Recovery and Business Continuity
DR and BC are critical components of an organization's resilience strategy, designed to ensure that a company can continue to operate in the face of significant disruptions. Natural disasters like earthquakes or floods and man-made disasters like terrorist and cyber attacks. While often mentioned together, the two concepts have distinct focuses and methodologies. 

The goal of **Disaster Recovery** is to minimize downtime and data loss, ensuring that the organization can quickly resume it's essential functions  A typical DR  plan includes detailed procedures for backing up data, replicating systems and failover to alternate sites or cloud environmrnts.

The concert analogy
- Hosting a big concern in a park, everything planned, but then it starts raining or there is a power outage.
- DR and BC are like your backup plans to keep the show going despite the unexpected issues.

**Disaster Recovery**
- Think of it as like bringing an umbrella or generator to the concert. DR Focuses on restoring the critical parts that have failed so that the event can continue with minimal interruption. In a business, it involves steps to recover important systems and data after something bad happens, it's about getting the essential pieces back up and running as quickly as possible.

**Business  Continuity**
- This is a broader plan. It's like having a contingency for moving the concert indoors if the weather forecast looks bad or arranging for an acoustic performance if all else failed. BC ensures that no matter what happens, the business can keep going, even if adjustments are needed. For companies, BC means figuring out how to maintain operations during and after a disruption. This could involve employees working from home, using alternate suppliers or relocating to a temporary office.

A well-developed DR/BC strategy can mean the difference between an organisation weathering a crisis or succumbing to it. These plans not only protect against financial losses, but maintain customer trust, meet regulatory requirements, and safeguard an organization's reputation.


### Responsibility
Typically falls to a dedicated team within an organization, often led by a Business Continuity Manager or a similar role. Working close with IT, operations and executive leadership to develop, implement and maintain DR/BC plans. They conduct risk assessments, identify critical business functions, set **Recovery Time Objectives (RTOs)** and **Recovery Point Objectives (RPOs)**, and design strategies to meet said objectives.

Penetration testers can play a valuable role in this process, helping to identify vulnerabilities that could compromise DR and BC efforts and testing the effectiveness of recovery procedures.


## Cloud Security
In essence, the cloud is like a high-tech, shared storage facility where multiple persons store their data. Since multiple people use it, you must take steps to ensure that your data is accessible only to you. Cloud security is like the combination of locks, security cameras and guards at the storage facility that protect your belongings. It's all the measures taken to ensure the safety of your data and applications when stored in the cloud.

Both you and the facility owner (cloud service provider) play a role in ensuring the safety of your data. The facility provides overall security (the infrastructure) while the individual is responsible for locking their 'storage unit' (their data and applications), this is called the **shared responsibility model**.

Several things could compromise the safety of your belongings.
- An unauthorized individual could gain access to your sensitive information (**a data breach**)
- The facility's access systems may have flaws that allow unauthorized persons to enter e.g (**insecure APIs**)
- Improper settings may unintentionally expose data to the public (**misconfigured cloud storage**)
- Attackers may gain access to your account and access your data without your permission (**account hijacking**)

### Key Areas of Cloud Security
To protect against these threats, cloud security focuses on several key areas

**Data protection** - Involves measures like encrypting the data both when it's at rest and in transit.

**Identity and Access Management (IAM)** - Ensuring that only authorized individuals can enter the storage unit. It's like having a personalized key or access code that only you know.

**Network security** - Comparabe to having secure hallways and monitored entrances in the facility, preventing unauthorized persons from 'wandering around'. This includes firewalls and VPNs that protect data as it moves through the network. (*wouldn't these also fall under Data protection?*)

**Compliance** and **Governance** - Involves adhering to rules that everyone must follow, like not storing illegal items in the facility. In business terms, it means following laws and regulations about how data is handled and secured.


### Responsibility
1. **Cloud service providers** - Handle the overall security of the cloud, providing a afe environment for everyone.
2. **You / Administrator** - are responsible for securing your own individual storage unit. Pragmatically, this means the implementation of strong passwords, user access management and safeguarding your data within the cloud.
3. **Security teams** - within organizations plan and oversee these measures. They develop strategies, conduct risk assessments and ensure that both the technical and human elements of security are addressed effectively.

The efficacy of these security measures rests on regular testing and vigilance, like the employment of penetration tester to simulate attacks and identify weaknesses before malicious actors can exploit them. 

Cloud security requires constant attention and updates to protect against evolving cyber threats. This involves patching vulnerabilities, updating security protocols, monitoring for suspicious activities, and educating users about best practices. Both the cloud provider and the customer must be proactive in maintaining a secure environment, working together to ensure that all safeguards are current and effective.


## Physical Security
The protection of the actual hardware and facilities that store and process data, including computers, servers, server racks, network equipment and even printed documents. The goal is to prevent unauthorized physical access, which could lead to data breaches, theft, or damage.

Physical security is a comprehensive approach involving a wide range of elements, from architectural considerations in building design to access control systems, surveillance, environmental controls and personnel security practices. The primary goal of physical security is to create layers of protective measures that deter, detect, delay, and respond to potential physical threats. This layered approach, often referred to as "defense in depth," ensures that if one security measure fails, others are in place to maintain protection.

It is crucial for several reasons:

1. It protects valuable assets including expensive equipment and critical data stored on physical devices from theft or damage.
2. It safeguards personnel, ensuring the safety of employees and visitors within a facility.
3. It helps maintain operational continuity by preventing disruptions caused by physical security breaches.
4. It often forms a critical part of regulatory compliance, with many industries required to implement specific physical security measures to protect sensitive information.

### Responsibility
Typically falls under the purview of a dedicated physical security team or department.  This team often reports to a Chief Security Officer (CSO) or a Chief Information Security Officer (CISO) in organizations where physical and information security are closely integrated. The physical security team works closely with facilities management, human resources, and IT departments to implement and maintain security measures. 

However, the responsibility for physical security typically involves other several roles within an organization:

- **Facilities Management Team**: They maintain the building and ensure that physical security measures are in place and functioning.
- **IT Security Team**: They focus on securing the hardware and network equipment, often working closely with physical security teams.
- **All Employees**: Everyone has a role in following security protocols, such as not propping open secure doors or sharing access cards.

Testing physical security is a specialized field that requires a unique set of skills and knowledge. Penetration testers with the extended focus of physical tests, also known as Red Teamers, are professionals who simulate real-world attacks to identify vulnerabilities in physical security measures. Such physical vulnerabilities could be:
- Unsecured access points
- Weak lock
- Inadequate perimeter security
- Poor key management
- Insufficient lighting
- Exposed IT Infrastructure
- Lack of visitor management
- Unattended workstations

These tests can range from attempting to bypass access control systems to social engineering attacks aimed at manipulating personnel into granting unauthorized access. Physical security testing also includes assessing the effectiveness of security cameras, testing the response times of security personnel, and evaluating the resilience of physical barriers.

In the context of information security, physical security plays a crucial role in protecting the confidentiality, integrity, and availability of data. Even the most sophisticated cybersecurity measures can be rendered ineffective if an attacker gains physical access to systems or storage devices. Therefore, a comprehensive information security strategy must include robust physical security measures to truly protect an organization's information assets.
