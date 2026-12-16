# QR-Generator
its generate qr code from any upi id.

*Introduction:
The QR Code Generator from UPI ID is a Python-based application that generates a QR code containing a UPI payment address. 
Users can scan the generated QR code using a compatible UPI application to initiate a payment.
The project uses Python libraries to create and save QR codes. It demonstrates how Python can be used in digital payment-related applications.
Important: This project generates a payment QR code only. It does not process payments or verify transactions.

*Objectives:
- To generate QR codes using Python.
- To understand the concept of UPI payment links.
- To learn how external Python libraries work.
- To save QR codes as image files.
- To explore practical applications of Python in digital payments.

*Technologies Used:
- Programming Language: Python
- Library: qrcode
- Image Processing: Pillow
- Platform: VS Code / PyCharm

*Working Principle:
The application accepts the following details:
- UPI ID
- Payee name
- Payment amount (optional)
It creates a UPI payment URI and converts it into a QR code.
