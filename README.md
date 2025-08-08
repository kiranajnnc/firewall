

# Setup and use of Firewall on Windows/Linux

A short explanation of what the project or document is about.

Example:

# Firewall Configuration Example
How to set up and test basic firewall rules using Windows Defender Firewall or Linux UFW.


***

### 2. *Add a Table of Contents (optional for long docs)*

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Commands](#commands)
- [FAQ](#faq)
- [License](#license)


***

### 3. *Describe Prerequisites or Requirements*

## Requirements
- OS: Windows 10/11 or Ubuntu 22.04+
- Admin/Sudo access


***

### 4. *Give Clear Steps / Usage Instructions*

## Usage

1. Install UFW (Linux):  
   
   sudo apt update
   sudo apt install ufw
   

2. Enable UFW:  
   
   sudo ufw enable
   

3. Allow port 80:  
   
   sudo ufw allow 80
   

4. Block port 80 (for testing):  
   
   sudo ufw deny 80
   

5. To remove block:  
   
   sudo ufw delete deny 80
   

_For Windows steps, give equivalent instructions using the graphical interface and screenshots if possible._


***

### 5. *Document GUI Steps (if any)*

## Windows Defender Firewall (GUI Steps)

- Open Firewall from Control Panel > Advanced Settings
- To block a port:
  - Click "Inbound Rules" > "New Rule" > "Port" > Enter number > "Block the connection"
- To remove a rule:
  - Find the rule by its name, right-click and Delete


***

### 6. *Explain How to Verify and Test*

## Testing

- Open a browser and go to http://localhost or the relevant port
- If blocked, should show “unable to connect”
- Remove the test rule to restore access


***

### 7. *Provide a Summary or Key Points*

## Summary

This guide demonstrates how to control network traffic via firewall rules using both command-line and GUI methods. Firewalls inspect network packets and allow or deny access based on your settings.


***

### 8. *Optionally Add FAQ, Contact, or License*

## FAQ

- **Q:** What is a firewall?
  **A:** Software/hardware that controls network access based on rules.

## License

[MIT](LICENSE)


***

### Example: Simple README.md Template

markdown
# Firewall Configuration Demo

This guide explains how to configure and test basic firewall rules on both Windows and Linux (UFW).

## Requirements
- Windows 10/11, or Ubuntu/Debian Linux
- Administrator or sudo privileges

## Steps

### On Linux (UFW)

sudo apt update
sudo apt install ufw
sudo ufw enable
sudo ufw deny 80


To delete test block rule:

sudo ufw delete deny 80


### On Windows
- Go to Windows Defender Firewall > Advanced Settings
- New Rule > Port > Enter 80 > Block the connection

## Testing
- Access http://localhost from your browser. If blocked, rule is applied.

## Summary
This document helps you set, test, and revert firewall rules using GUI and CLI methods.

##Interview Questions & Answers
1. What is a Firewall?
A firewall is a system that monitors and controls incoming and outgoing network traffic based on pre-established security rules.

2. Why are Firewalls Needed?
They protect systems from unauthorized access, cyber threats, and can be used to control access to/from a network.

3. How do you check if a firewall is enabled?

Windows: Control Panel or netsh advfirewall show allprofiles

Linux (UFW): sudo ufw status

4. How do you allow/block a port with a firewall?
By adding a rule to allow or deny traffic on that specific port as described above.

5. How do you verify firewall rules?
After configuring a rule, try to access the blocked/allowed service. Also, list current rules (ufw status or Windows Firewall rules



Citations:
[1] 1000205641.jpg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/68628770/d99ccbf6-272f-402d-a612-5065cd552b87/1000205641.jpg
