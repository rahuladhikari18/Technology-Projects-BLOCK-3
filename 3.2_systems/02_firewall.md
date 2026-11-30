# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/2df961e0-2f3f-4cf5-8485-61fc659ca4fe" />


------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/22436e84-dcac-427d-8efc-3936d847b035" />


### Questions

1.  What message appears after enabling the firewall?
   ANSWER = The message displayed is: Firewall is active and enabled on system startup.
2.  Why are firewalls important?
   ANSWER = Firewalls are important because they protect computers and networks from unauthorized access, block harmful traffic, prevent cyberattacks, and keep personal information and data safe.

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/8dd4c890-768e-4f28-8e76-d1cea55cf1a5" />


### Questions

1.  What rule was added?
   ANSWER = A  rule was added to allow SSH connections (OpenSSH) through the firewall
2.  Why must SSH be allowed?
   ANSWER = SSH must be allowed because it enables secure remote access to a computer or server, allowing administrators to manage it remotely.

### Reflection

Explain how firewalls help protect systems from unauthorised access.
ANSWER = Firewalls help protect systems from unauthorised access by blocking unwanted network traffic and allowing only trusted connections. They help prevent cyberattacks and keep systems and data secure.
