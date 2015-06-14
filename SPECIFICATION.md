# Project Specification

### Overview

The Specification for this project is to provide a simple program that will function like an ATM machine and allow users to withdraw money from their bank accounts.

The system should allow for multiple instances of the program to run at once and be able to access the bank records. Each user will have a **Bank Account Number** and a **PIN Number** assigned to their account, these they will use to authenticate with the system.

The ATM Machine program should provide the following functionality:

* Allow users to authenticate with the machine using a Bank Account number or their Name and a PIN Number.
* Allow users to **view** their **balance** and other account details **on-screen**.
* Allow users to **transfer** funds to **other accounts**.
* Allow users to **'print'** an advice slip (this will actually be displayed as a pop-up window with the option to copy text or save to file).

Additional features that would be nice to have but are not essential:

* Allow users to **withdraw cash** from their account.
* Allow users to **deposit cash** into their account.

> The two features above would probably have to be implemented using some form of cryptographic codes that users can save as files. The files themselves would then act as the actual bank notes and these could be emailed or shared with others in the same way that physical bank notes can be exchanged.

### Appearance

The Program should make appropriate use of GUI Widgets and images to appear like an ATM machine. It should have a numeric 0-9 digit PIN pad with `Enter`, `Clear` and `Cancel` buttons just like a real ATM Machine. Additionally, it should have a 'screen' which will display textual instructions and function just as the screen of a real ATM machine. The screen should have between 4 and 6 buttons evenly distributed between the left and right sides of the screen. These will be used for choosing on-screen options.

There should be an image of a bank-card slot which when clicked will allow the user to enter their bank-account number or name. This will simulate the process of inserting a bank card into a machine.