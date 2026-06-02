# encrypting-in-kali-linux-
How to Encrypt and Decrypt a File in Linux
Here’s a clear, step-by-step breakdown of the process:
Step 1: Go to the Desktop
cd Desktop
This command takes you to your Desktop folder.
Step 2: Create a New File
touch encryption.txt
This creates an empty file named encryption.txt.
Step 3: Add Content to the File
echo "This is my secret message" > encryption.txt
This writes some text inside the file.
Step 4: Check the File
ls
This lists all files to confirm encryption.txt is there.
cat encryption.txt
This displays the content inside the file to make sure it was written correctly.
Step 5: Encrypt the File
gpg -c encryption.txt
	•	This encrypts the file using GPG.
	•	You will be asked to enter a password (twice) to protect the file.
	•	After encryption, a new file called encryption.txt.gpg is created.
Step 6: Confirm Encryption
ls
You should now see encryption.txt.gpg.
cat encryption.txt.gpg
This shows the encrypted content (it will look like random, unreadable characters).
Step 7: Delete the Original File
rm encryption.txt
This removes the unencrypted original file for security.
ls
Confirm that only encryption.txt.gpg remains.
Step 8: Decrypt the File
gpg -d encryption.txt.gpg
	•	This decrypts the file.
	•	You will be asked to enter the same password you created earlier or not.
	•	The decrypted content will be displayed on the screen.