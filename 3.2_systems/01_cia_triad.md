# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
  ANSWER = Only the file owner (user) can read the file because chmod 600 secrets.txt gives read and write permissions only to the owner. Other users cannot read or modify it.
  
- How does file permission protect confidentiality?
  ANSWER = File permissions protect confidentiality by restricting access to sensitive information. By using chmod 600, only the owner can read and write the file, preventing other users from accessing confidential information without permission.
  

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?
   ANSWER = A hash converts the contents of a file into a unique fixed-length string of characters using an algorithm such as SHA-256. It is used to check whether a file has been changed.

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
  ANSWER = Yes, the hash changed because modifying the contents of the file produces a different hash value.
- Why do security systems use hashing?
  ANSWER = Security systems use hashing to:
            - Check data integrity.
            - Detect unauthorised changes to files.
            - Verify that data has not been modified.
            - Securely store passwords.


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
  ANSWER =System uptime is important because it ensures that computers, servers and networks remain operational and accessible when users need them. It helps prevent interruptions and ensures services run smoothly. 
- What happens if a system is unavailable?
  ANSWER = A system is unavailable:
           - Users cannot access files or services.
           - Work and communication may be interrupted.
           - Businesses may lose money.
           - Important data and services may become inaccessible.

## Deliverables
Include:
- Screenshot of file permissions
   <img width="1280" height="960" alt="WhatsApp Image 2026-11-30 at 1 32 49 PM" src="https://github.com/user-attachments/assets/78a48477-4b73-4ef9-9f16-e3149672daa2" />

- Screenshot of hash results
  <img width="1280" height="960" alt="WhatsApp Image 2026-11-30 at 1 32 49 PM" src="https://github.com/user-attachments/assets/6e6c8431-64e9-4e25-9d95-9eddf2db7c28" />

- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
    ANSWER = This activity demonstrated the CIA traid are:
                1. Confidentiality: Using chmod 600 restricted access to the file so only the owner could read and write it.
                2. Integrity: Using SHA-256 hashing helped detect changes made to the file and ensured data had not been modified without detection.
                3. Availability: Using uptime and top helped monitor system performance and check that the system was running properly.
                   Conclusion: The CIA Triad helps protect information by ensuring it remains confidential, accurate and available whenever needed.
