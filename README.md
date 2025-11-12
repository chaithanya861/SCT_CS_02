# SCT_CS_02
A simple GUI-based Python application for encrypting and decrypting images using XOR and pixel-swapping techniques. Built with Tkinter and PIL, this tool allows users to secure image data with lightweight visual cryptography methods.
Absolutely, Chaithanya! Here's a more human-friendly, conversational version of your `README.md` — perfect for making your GitHub repo feel approachable and polished:


 Image Encryption Tool

Welcome to the Image Encryption Tool — a simple, beginner-friendly Python app that lets you encrypt and decrypt images using two fun techniques: XOR encryption and pixel swapping. Whether you're exploring basic image processing or just want to scramble your photos for fun or learning, this tool is a great place to start.

 What It Does

-  XOR Encryption: Apply a bitwise XOR operation to your image using a numeric key. Reversible with the same key.
-  Pixel Swapping: Scrambles the image by swapping pixels in a checkerboard pattern. Apply it again to reverse the effect.
-  Supports JPG, PNG, BMP
-  No coding needed — just click and go with a clean Tkinter GUI.

 Requirements

Before you run the app, make sure you have Python 3 installed. Then install the required libraries:

```bash
pip install pillow numpy
```

 How to Use It

1. Run the app:
   ```bash
   python main.py
   ```
2. Use the GUI to:
   - Select an image file
   - Choose a method: `xor` or `swap`
   - Enter a key (only for XOR)
   - Click **Encrypt** or **Decrypt**

3. The processed image will be saved in the same folder with `_encrypt.png` or `_decrypt.png` added to the filename.

 What the Interface Looks Like

```
+------------------------------+
| Select Image: [__________]  |
| [Browse]                    |
| Method: [xor | swap]        |
| Key (for XOR): [123]        |
| [Encrypt]   [Decrypt]       |
+------------------------------+
```

 Project Structure

```
image-encryption-tool/
├── main.py          # The main app script
├── README.md        # You're reading it!
```

This tool is meant for learning and experimentation. It’s not designed for serious security use — so don’t rely on it to protect sensitive data.


---

If you’re curious about how the encryption works under the hood or want to contribute improvements, feel free to dive in. Pull requests are welcome!

Let me know if you’d like help adding a project logo, demo GIF, or turning this into a standalone executable.
