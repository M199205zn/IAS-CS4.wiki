### **Cryptanalysis and Steganography**

#### **1. Cryptanalysis**  
Cryptanalysis is the study of analyzing and breaking cryptographic security systems to decrypt encrypted information without prior knowledge of the key. It is used to test the strength of cryptographic algorithms and ensure data protection.

##### **Cryptanalysis Techniques**
1. **Brute Force Attack**  
   - This involves systematically trying all possible keys until the correct one is found.  
   - Example: A hacker tries all possible 6-digit PINs (000000 to 999999) to unlock an encrypted file.  
   - **Limitation**: Computationally expensive for strong encryption.

![image](https://github.com/user-attachments/assets/a78f9f5b-d2ef-4409-afe2-73d8149f5b6e)

---

2. **Ciphertext-Only Attack**  
   - The attacker only has access to the encrypted message (ciphertext) and attempts to decipher it without knowing the plaintext or key.  
   - Example: A hacker intercepts an encrypted email but has no original message to compare.  

![image](https://github.com/user-attachments/assets/441197bf-6de2-49df-ac1c-aae6959c80b5)

---

3. **Known-Plaintext Attack**  
   - The attacker has both the plaintext and its corresponding ciphertext and tries to deduce the key.  
   - Example: A hacker sees an encrypted "Hello" message and its ciphertext, then analyzes patterns.

![image](https://github.com/user-attachments/assets/f4e2f014-d363-452a-8ed2-514dd8276235)

---

4. **Chosen-Plaintext Attack**  
   - The attacker chooses a plaintext message and obtains its corresponding ciphertext to analyze encryption patterns.  
   - Example: Testing different messages on an encryption system to detect weaknesses.

![image](https://github.com/user-attachments/assets/0ef1b43c-c749-42f3-9c18-eac402c95f39)

---

5. **Man-in-the-Middle Attack (MITM)**  
   - An attacker intercepts and alters communication between two parties.  
   - Example: A hacker intercepts and alters an SSL/TLS connection between a browser and a bank’s website.

![image](https://github.com/user-attachments/assets/943c345e-102d-4d11-ba2e-353781187b00)

---

6. **Side-Channel Attack**  
   - Analyzes physical properties (like power consumption, timing, or electromagnetic leaks) to break encryption.  
   - Example: Measuring CPU processing time to guess an encryption key.

![image](https://github.com/user-attachments/assets/7ece3c97-255f-495d-9a0a-b50e84b61013)

---

#### **2. Steganography**  
Steganography is the practice of hiding secret data inside non-secret files, such as images, videos, or text, without altering their appearance significantly.

##### **Methods of Steganography**
1. **Least Significant Bit (LSB) Substitution**  
   - Alters the least significant bit of pixels in an image to hide data.  
   - Example: Changing pixel values slightly in a .PNG image to encode a secret message.  
   - **Limitation**: Detectable using statistical analysis.

![image](https://github.com/user-attachments/assets/8430ee7a-e5c2-437c-87fb-4a2fb4924b46)

---

2. **Text Steganography**  
   - Uses spaces, font variations, or hidden characters in text files to conceal messages.  
   - Example: Extra spaces between words forming a secret binary code.  
   - **Limitation**: Easily altered if text formatting changes.

![image](https://github.com/user-attachments/assets/22ece7bf-1384-4299-8130-dd277b5d145a)

---

3. **Audio Steganography**  
   - Embeds secret messages in sound files by modifying inaudible frequency ranges.  
   - Example: Encoding data in MP3 audio noise levels.  
   - **Limitation**: Distortion may occur after compression.

![image](https://github.com/user-attachments/assets/c2dccb18-b405-4e3b-bd7e-fce472f5e172)

---

4. **Video Steganography**  
   - Hides messages within video frames or metadata.  
   - Example: A hidden QR code in one frame of a movie.  
   - **Limitation**: Large file sizes make detection easier.

![image](https://github.com/user-attachments/assets/46323d7c-3e88-4ca2-b15a-5794b1a2ebcc)

---

5. **Network Steganography**  
   - Encodes data within network protocols (TCP, UDP, ICMP).  
   - Example: Hiding data in HTTP headers.  
   - **Limitation**: Detectable with deep packet inspection.

![image](https://github.com/user-attachments/assets/a65173ac-1b1e-447f-999a-356d0cbc393e)

---

##### **Limitations of Steganography**
- **Low Capacity**: Limited data can be hidden without noticeable changes.  
- **Detection Risk**: Advanced steganalysis techniques can reveal hidden messages.  
- **File Modification**: Any compression or editing can corrupt hidden data.  

