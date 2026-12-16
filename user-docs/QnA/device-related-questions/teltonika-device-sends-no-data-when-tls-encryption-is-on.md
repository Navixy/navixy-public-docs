---
title: Teltonika device sends no data when TLS encryption is on
description: "Set TLS encryption to None in Teltonika Configurator so Navixy can read the Codec 8, Codec 8 Extended, or Codec 16 records of the device."
tags:
  - legacy
---

# Teltonika device sends no data when TLS encryption is on

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

My Teltonika GPS device is set to encrypt its connection to the server, and Navixy shows no data from it. Where do I turn the encryption off in Teltonika Configurator, and why can't Navixy read the data?

## Answer

Navixy reads Teltonika records in the Codec 8, Codec 8 Extended, and Codec 16 formats, over TCP or UDP. When **TLS encryption** is on, the device sends its records only over an encrypted connection, and Navixy doesn't accept encrypted connections. Turn the encryption off in Teltonika Configurator.

### Turn off TLS encryption

Open [Teltonika Configurator](https://wiki.teltonika-gps.com/view/Teltonika_Configurator_versions) in the version that matches the device firmware. Connect the device, or open its configuration file.

1. Open **GPRS**.
2. Under **First Server Settings**, find **TLS encryption**. On the FMC130, this is parameter **2020**. The options are **None** and **TLS/DTLS**. The FMC003 has the same setting in the same place.
3. Set **TLS encryption** to **None**.
4. Set **Domain** and **Port** to the Navixy server for your region: `tracker.navixy.com` for the EU server, or `tracker.us.navixy.com` for the US server. The port is **47776** on both servers, for every Teltonika model.
5. If the device also sends data to a second server, open **Second Server Settings** and set **Encryption** to **None**. On the FMC130, this is parameter **2021**. It's the same setting as **TLS encryption** of the first server, with a different label.
6. Save the configuration to the device.

Keep **Protocol** set to TCP or UDP. Navixy accepts both on port 47776.

Don't upload a certificate for Navixy: Navixy doesn't provide one for port 47776. In Teltonika Configurator, a server certificate is uploaded under **Security**, on the **Certificates** tab. Teltonika's TLS guides name this file `root.pem`.

The record format is set under **System**: Codec 8, Codec 8 Extended, or Codec 16, depending on the model. **TLS encryption** is a separate setting under **GPRS**. It decides whether the device encrypts these records before it sends them.

### What the device does when TLS encryption is on

TLS (Transport Layer Security) is a protocol that encrypts the connection between two computers. DTLS is the version of TLS for UDP. Teltonika devices support TLS 1.1 and 1.2.

With **TLS/DTLS** selected, the device sends no records until the server proves its identity:

1. The device connects to the server address and port.
2. The device and the server start the TLS handshake. The handshake is an exchange of messages that sets up the encryption before any data is sent.
3. The server sends its certificate. The device continues only if it trusts this certificate, because it matches the certificate uploaded to the device.
4. The device and the server agree on encryption keys for this connection only.
5. The device sends its records, encrypted with these keys.

Every new connection starts with a new handshake and new keys.

### Why Navixy can't read the data

Navixy doesn't send a certificate, so the handshake doesn't complete. Navixy receives only handshake messages. They don't contain records, and they don't contain the IMEI that tells Navixy which device is connecting.

Navixy also sends commands to the device over this connection. When the handshake doesn't complete, the device doesn't receive commands either.

To read encrypted data, Navixy would need the certificate and the private key of the server that the device trusts. The certificate on the device belongs to a server that the customer runs, and the private key stays on that server. Navixy doesn't have them. Port 47776 receives data from all Teltonika devices and reads the records without decryption.

With **TLS encryption** set to **None**, the device sends its records and receives commands over an unencrypted connection. Navixy has no separate address or port for TLS connections.

## Links

* [How do I find the port for a given device?](../using-navixy/how-do-i-find-the-port-for-a-given-device.md)
* [FMC130 GPRS settings (Teltonika)](https://wiki.teltonika-gps.com/view/FMC130_GPRS_settings)
* [FMC003 GPRS settings (Teltonika)](https://wiki.teltonika-gps.com/view/FMC003_GPRS_settings)
