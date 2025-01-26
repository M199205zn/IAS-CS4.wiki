### **Security Attacks and Mechanisms**
Security attacks are deliberate actions aimed at breaching the security of systems, networks, or data. They exploit vulnerabilities to compromise confidentiality, integrity, or availability. To counter these, **security mechanisms** are implemented to detect, prevent, or recover from these attacks. Common mechanisms include encryption, firewalls, intrusion detection systems, and access controls.

---

### **Types of Security Attacks**
1. **Passive Attacks**  
   Passive attacks involve intercepting or monitoring data transmissions to gather information without altering the data or affecting the system.  
   Examples:
   - **Eavesdropping**: Listening to private communications to extract sensitive information.
![image](https://github.com/user-attachments/assets/fba63d25-7ff8-4b44-b4ae-ab6d71ca2cdf)


   - **Traffic Analysis**: Observing patterns in data flow to deduce valuable information.
![image](https://github.com/user-attachments/assets/f0658595-c935-491f-9ce5-573146975181)



   - **Snooping**: Unauthorized monitoring of files or user activity.
![image](https://github.com/user-attachments/assets/df902801-24b7-4a01-ab2a-5a6c22cd75c3)


   Characteristics:
   - Harder to detect since they do not alter data.
   - The primary goal is to compromise confidentiality.

2. **Active Attacks**  
   Active attacks involve directly manipulating or altering data, systems, or communications to disrupt operations or gain unauthorized access.  
   Examples:
   - **Man-in-the-Middle (MITM)**: Intercepting and altering communication between two parties.
![image](https://github.com/user-attachments/assets/bc764240-cabf-4b97-8a4b-c3e96475efbe)


   - **Replay Attack**: Reusing captured data, like session tokens, to gain unauthorized access.

![image](https://github.com/user-attachments/assets/c0129e15-ecb5-4016-bb96-7f6df8495fc6)

   - **Denial of Service (DoS)**: Flooding a system with requests to disrupt its functionality.
![image](https://github.com/user-attachments/assets/12c79a48-901c-4c6f-a39e-53491d06b60b)


   - **Spoofing**: Impersonating another entity to gain access or manipulate data.
![image](https://github.com/user-attachments/assets/e64bc491-3bb1-4615-87f6-82f4ae49a363)


   Characteristics:
   - Easier to detect since they actively alter data or systems.
   - The primary goal is to compromise integrity, authentication, or availability.

---

### **Security Services**
Security services are mechanisms designed to protect information and ensure secure communication. Key services include:

1. **Confidentiality**  
   - Ensures that information is accessible only to authorized individuals.
   - Achieved through encryption techniques like AES or RSA.
   - Example: Encrypting sensitive emails to prevent unauthorized access.

2. **Integrity**  
   - Ensures that data remains accurate and unchanged during storage or transmission.
   - Achieved using checksums, hash functions (e.g., SHA-256), and message authentication codes (MAC).
   - Example: Verifying a file's checksum to ensure it hasn’t been tampered with.

3. **Authentication**  
   - Confirms the identity of users, devices, or systems.
   - Achieved using passwords, digital signatures, certificates, and multi-factor authentication.
   - Example: Logging in to a system using a password and a one-time code.

4. **Other Supporting Security Services** (Optional Details)
   - **Availability**: Ensures systems and data are accessible when needed (e.g., through redundancy and backup systems).
   - **Non-repudiation**: Prevents entities from denying their actions (e.g., using digital signatures).

---
