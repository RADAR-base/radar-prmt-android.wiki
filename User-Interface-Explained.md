# Installation from Google Playstore
![Login Screen](images/Login_Screen.png)


# QR Scan Login
A QR Code is provided for the participant to authenticate the app as a RADAR data source
![QR Code Scanning](images/scan_QR.png)


# Password Login
Alternatively a password may be used to login to the application.

# User Interface Overview
![Overview](images/E4_pebble_connected2.png)

# Interaction fields
There are three fields with which a user can interact with the application.

## Device key input
![Device Key](images/serial_number.png)

For the Empatica E4 a device key can be entered to only allow connection to a specific Empatica E4. This is especially helpful if multiple E4's are being turned on at the same time, and are all searching for a connection. The key that is required, is a 6 character code written on the back of the E4 ("S/N: A00XXX").

Multiple keys can be entered by separating them by a semicolon (';') or comma (','), allowing two or more E4's to connect.

## Scan button
![SCAN](images/scan_button.png)

By pressing this button, the device gets disconnected and the connection will start a scan for new devices. This can be used if the wrong device was connected to the application.

## Patient id input
![Patient id](images/patient_id_input.png)
In this menu, the patient or group id can be entered. This id is sent with all records produced from this application and serves to identify to which patient the data belongs.

# Data fields
The other fields display information of the connected devices and the connection of the application to the server and Firebase.

## Device name
The name of device, including the Device key, are shown in this field.

## Sensor readings
The latest sensor reading is shown for temperature, heart rate and acceleration. The pebble does not measure temperature, the phone does not measure heart rate as well.
The battery level is shown in four stages: full, 50%, low and critical.

## Number of records sent
![Just now, new records were sent](images/records_sent.png)

This column shows how many records were sent to the server for that device, for all topics. In addition this field shows how long ago the last records were sent. By default, every ten seconds the records are sent to the server.

## Kafka server Status
![Server connected](images/server_status.png)

The connection status of the server can either be connected (green), disconnected (red), uploading (arrow) or upload failing (warning sign). Besides the status, this line also shows what topic is most recently uploaded and how many records were sent or whether sending has failed (e.g. when the connection timeouts).

## Firebase Status
![Firebase disconnected](images/firebase_status.png)

For the remote configuration of global parameters, a connection to Google Firebase is required. Firebase depends on Google Services and the Google Play Store. When these apps are not installed, the application will not be able to connect to Firebase and the remote configuration will not work.
