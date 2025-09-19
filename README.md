QR Code Generator 📱

A simple Python project to generate QR Codes from text, email, links, or any data you want.



Features

Quickly generate QR Codes with a single line of code.

Save the output as a PNG image.

Customize input text, link, or email.

Ready for further expansion.

Requirements

Python 3

qrcode and Pillow libraries

pip install qrcode[pil]

Usage

Open or create the Python file (e.g., generate_qr.py).

Enter your text or email:

import qrcode as qr

# Replace with your desired text or email
img = qr.make("ali.ali.adelnia2023@gmail.com")
img.save('test2.png')


Run the code:

python generate_qr.py

 <img width="681" height="267" alt="Capture" src="https://github.com/user-attachments/assets/d7f26866-3eeb-47c5-8156-f81a40d4d2b8" />


The output file test2.png will contain the generated QR Code.

<img width="456" height="491" alt="11111" src="https://github.com/user-attachments/assets/f3988ef4-1b07-4a58-8ee6-3f115efe88c6" />

Advanced Features (Optional)

Generate a QR Code with custom colors and size:

qr_obj = qr.QRCode(
    version=1,
    box_size=10,
    border=5
)
qr_obj.add_data("ali.ali.adelnia2023@gmail.com")
qr_obj.make(fit=True)

img = qr_obj.make_image(fill_color="black", back_color="white")
img.save("custom_qr.png")


Create a GUI using Tkinter to generate multiple QR Codes simultaneously.

Save output in different formats like JPG or SVG.

License

This project is licensed under the MIT License
 and is free to use.
