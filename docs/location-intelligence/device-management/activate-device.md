---
description: "Create a GPS device in Navixy: choose automatic or manual setup, or an emulator, select the model, enter the details, and wait for the device to connect."
tags:
  - guide
  - beta
---

# Create a device

Creating a GPS device in **Devices** connects it to the Navixy platform. After you create it, the device appears in the **Device list**. It starts to send its data as soon as its settings tell it where to send them.

This page is for anyone who adds GPS devices to a workspace. Create each device once, when you install it.

A device needs two settings before it can send data: the address of the Navixy server and the access point name (APN) of the mobile carrier of its SIM card. You choose who sets them:

- **Automatic setup:** Navixy sends the settings to the device in a configuration SMS. You enter the phone number of the SIM card and the APN, and you don't configure the device by hand.
- **Manual setup:** You set the server address, the port, and the APN on the device yourself, for example in the configuration tool of the manufacturer. Navixy sends nothing to the device.

{% hint style="info" %}
Automatic setup is coming soon. Until then, create devices with manual setup.
{% endhint %}

Choose automatic setup when the SIM card can receive SMS. Choose manual setup when you configure devices before you install them, or when the SIM card can't receive SMS. For an NGP device, always choose manual setup.

To try Navixy without a GPS device, create an emulator. An emulator is a virtual device: Navixy generates its data along a route in a city. See [Enter the details of an emulator](#enter-the-details-of-an-emulator).

If Navixy doesn't decode the protocol of your device, you can still connect it with the Navixy Generic Protocol (NGP). NGP also connects your own system that sends on data from devices, such as your own server. See [Enter the details of an NGP device](#enter-the-details-of-an-ngp-device).

**Before you start**, prepare the following:

- A GPS device of a supported model, with its SIM card installed and the device powered on
- The IMEI of the device, the device factory ID of a Suntech device, the ID of a [device with a vendor ID](#enter-the-details-of-a-device-with-a-vendor-id), or the device identifier of an NGP device
- A SIM card with mobile data
- The APN of the mobile carrier of the SIM card, with the APN username and password if the carrier uses them
- For automatic setup: the phone number of the SIM card, which must be able to receive SMS
- For manual setup: access to the configuration of the device
- A role that lets you create devices in the workspace, as described in [Access to Devices](README.md#access-to-devices)

An NGP device needs only its device identifier and the role. It needs no SIM card, APN, or phone number. An emulator needs only the role.

## 1. Start creating the device

**Devices** is part of Business Data Repository, so it's in the menu of every workspace that has Business Data Repository.

1. Go to **Devices**.
2. Point to **Create device**, and then click the setup you want:
   * **Automatic setup** (coming soon): "The platform will configure the device by SMS"
   * **Manual setup**: "You set the server address and port on the device"
   * **Emulator**: "The platform will send generated data from a virtual device"

   The **Create device** page opens on the **Model** step. The setup you chose shows next to the page title.

If the workspace has no devices yet, the **Device list** shows "No devices yet" and a **Create device** button with the same three setups.

To stop at any step, click **Cancel**. Navixy returns you to the **Device list** and doesn't keep what you entered.

### Start from an asset

You can also start from the asset that the device will belong to, such as a vehicle. Navixy then creates the device and assigns it to the asset in one step.

1. Go to **Assets**, open the tab of the asset type, and click <picture><source srcset="../.gitbook/assets/icons/edit-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/edit.svg" alt="Edit" data-size="line"></picture> in the asset's row.
2. Next to the **Device** field, click <picture><source srcset="../.gitbook/assets/icons/add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add.svg" alt="Create" data-size="line"></picture>.
   The **Create device** panel opens on the **Setup** step.
3. Select **Automatic setup**, **Manual setup**, or **Emulator**, and click **Next**.
   Until automatic setup is available, **Manual setup** is selected. The **Model** step opens. To change the setup, click **Back**.

The **Device** field has the same icon when you create an asset.

After the **Setup** step, the panel has the same steps as the **Create device** page, but no **Cancel** button. To stop, click <picture><source srcset="../.gitbook/assets/icons/close-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/close.svg" alt="Close" data-size="line"></picture>.

## 2. Select the model

The list shows the models that Navixy supports, grouped by vendor. Each vendor shows the number of its models. With **Emulator**, each vendor shows "Emulator" in place of the number.

1. In the search field, enter the model name, the model code, or the vendor name.
   Search ignores letter case, spaces, and the `-`, `_`, `.`, and `/` characters, so `fmb 920` finds **FMB920**.
2. Open the vendor group and select the model.
3. Click **Next**.

If you click **Next** without a model, the page shows "Select a device model".

If the list of models doesn't load, the page shows "Failed to load device models." Click **Try again** to load it again.

If no model matches your search, the list shows "No models match your search." Check the model name on the device label or on its box, and try the vendor name instead. If your model isn't in the list, Navixy doesn't decode its protocol yet. To connect the device in another way, see [Enter the details of an NGP device](#enter-the-details-of-an-ngp-device).

Select the exact model of the device. Navixy uses the model that you select to read the data of the device.

Some models are listed more than once, by firmware version or by hardware variant, for example **FM1100 FW 01.14-01.23** and **FM1100 FW since 01.24**. Select the entry that matches the firmware version of the device.

## 3. Enter the device details

At the top, the **Details** step shows the vendor and the model that you selected. To choose a different model, click **Back**. If you return to the same model, the form keeps the details you entered. If you select a different model, the form clears them.

The fields of the **Details** step depend on the setup.

### Enter the details for automatic setup

{% hint style="info" %}
Automatic setup is coming soon. This section describes its fields.
{% endhint %}

1. Optional: in **Name (optional)**, enter a name for the device, up to 255 characters.
   If you leave the field empty, Navixy names the device after its model and IMEI, for example `FMB920 356938035643809`.
2. In **Country code**, select the country of the SIM card.
   The United States is selected by default. To find a country, enter its name or its calling code.
3. In **Phone number**, enter the phone number of the SIM card, without the country code.
   Together with the country code, the number has 5 to 20 digits. You can enter it with spaces, brackets, or dashes, for example `(201) 555-0123`. The form keeps only the digits.
   You can also enter the full number with a plus sign and the country code, for example `+1 201 555 0123`: the form selects the country and removes the code. If it can't recognize the country code, it shows "Select the country from the list and enter the phone number without the country code". A number with letters shows "Phone number can't contain letters".
   When you leave the field with a valid number, the form shows "Failed to detect the mobile carrier. Enter the values in the "GPRS settings" section manually." and expands **GPRS settings**.
4. If **GPRS settings** is closed, expand it.
5. In **APN**, enter the access point name of the mobile carrier.
6. Optional: enter the **APN username (optional)** and the **APN password (optional)**, if the carrier uses them.
7. In **IMEI**, enter the 15-digit IMEI of the device.
   The IMEI is printed on the device and on its box.

The mobile carrier publishes the APN settings for its SIM cards, usually on its website. The APN, the APN username, and the APN password accept Latin letters, digits, and the `.`, `_`, and `-` characters, up to 40 characters each. The username and the password also accept `@`.

### Enter the details for manual setup

The **Details** step of manual setup has no phone number and no APN fields. Instead, it shows the **Server address** and the **Port** that the device must send its data to. They are under "Set the server address and port on the device".

1. Optional: in **Name (optional)**, enter a name for the device, up to 255 characters.
   If you leave the field empty, Navixy names the device after its model and IMEI, for example `FMB920 356938035643809`.
2. In **IMEI**, enter the 15-digit IMEI of the device.
   The IMEI is printed on the device and on its box.

You set the server address and the port on the device in [4. Create the device](#id-4.-create-the-device). The device page shows them again after you create the device. The port depends on the model.

If the server address doesn't load, the form shows "Failed to load the server address." You can still create the device. If the form shows "The server address isn't available yet.", your installation of Navixy doesn't publish a server address yet, and you can't set up the device by hand. Use automatic setup, or ask [your service provider or Navixy support](../who-manages-your-workspace.md).

### Enter the details of a Suntech device

A Suntech device reports its device factory ID instead of the IMEI. For a Suntech model, the **Details** step has a **Device factory ID** field in place of **IMEI**, with both setups. The other fields are the same.

- In **Device factory ID**, enter the factory ID of the device: 6 to 10 digits, for example `205952162`. The device factory ID is printed on the device label.
- If you leave **Name (optional)** empty, Navixy names the device after its model and device factory ID.

### Enter the details of a device with a vendor ID

Many devices identify themselves to Navixy with an ID that the vendor gave them, not with the IMEI. For the devices in the table, the **Details** step has a **Device identifier** field in place of **IMEI**, with both setups. The other fields are the same.

- In **Device identifier**, enter the ID that the device sends. Enter digits only, and keep the leading zeros:

  | Devices | What to enter |
  |---|---|
  | SinoTrack, Auto Leaders, LKGPS, GoTop, AMGPS, Toptracking, Ascend Group (i-Trac GPS), Angelstar, Maruti InfoTech, Autoseeker, and Shenzhen Dragon Technology | The 10-digit ID that the vendor gave the device |
  | Cantrack, MRD Technology, MIKA, and Tramigo | The 15-digit IMEI |
  | Carscop | CCTR-830: the 10-digit ID. CCTR-809: the 15-digit IMEI |
  | JamTrack | JM04: the 10-digit ID. JM05 and JM10: the 15-digit IMEI |
  | Esino and GPS-glaz | The 10-digit ID or the 15-digit IMEI, whichever the device sends |
  | HHD locks | The 12-digit device ID. It's the last 12 digits of the IMEI, unless another ID is set on the lock |
  | Jointech locks | JT701 and JT701D: a 10-digit ID. JT301A, JT301B, JT707A, and JT709A: a 12-digit ID. Other models: an ID of 10 or 12 digits |
  | Seeworld W15 | The terminal number, without leading zeros |

  If you don't know the ID, ask the vendor of the device. To see the state of an electronic lock and to lock it remotely, see [Electronic locks](electronic-locks/README.md).
- If you leave **Name (optional)** empty, Navixy names the device after its model and identifier.

If the ID has the wrong number of digits, the form shows "Use up to 64 characters" under the field when you click **Create**. Check the ID against the table. Navixy doesn't check the terminal number of a Seeworld W15: with a wrong number, the device is created but never connects.

### Enter the details of an NGP device

NGP is an open protocol for sending device data to Navixy. Navixy receives data in NGP 4.0, a version of this protocol. Use the **NGP device** model of the vendor **Navixy** in the following cases:

- Navixy doesn't decode the protocol of your device, and you don't want to wait until it does. You make the device, or your own server, send the data in NGP 4.0.
- Your own system receives data from devices and sends it on to Navixy, for example your own server or another tracking platform.

Create one NGP device for each device whose data you send. [Protocol overview](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/overview) explains how NGP 4.0 works.

Use manual setup for an NGP device. Navixy sends no configuration SMS to an NGP device, so automatic setup doesn't configure it. An NGP device needs no SIM card, phone number, or APN.

For an NGP device, the **Details** step has a **Device identifier** field in place of **IMEI**. The other fields are the same.

- In **Device identifier**, enter the identifier of the device: up to 64 characters, in any format. Your device or system sends this identifier with all its NGP 4.0 data, in the `device_id` field.
  The field and `device_id` must have exactly the same value, character for character, including letter case and leading zeros. Navixy removes spaces at the start and at the end of the field.
- Choose an identifier that other people can't guess, and don't use the IMEI of the device. NGP has no password: the identifier alone tells Navixy which device the data belongs to. See [Device identifiers instead of credentials](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/protocol-specification/transport-layer#device-identifiers-instead-of-credentials).
- If you leave **Name (optional)** empty, Navixy names the device after its model and identifier, for example `NGP device fleet7-3f9c2a81`.

After you create the device, set up your device or system to send the data. The NGP 4.0 pages give the connection settings and the message format. Start with [Getting started](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/getting-started).

If your device or system sent data before you created the device, wait a minute before you send again. Navixy ignores data with an identifier that no device has. It keeps ignoring that identifier for up to 45 seconds, even if you create the device in that time.

### Enter the details of an emulator

An emulator is a virtual device of the model that you selected. Navixy sends data for it as if a GPS device of this model drove along a route in a city. The **Details** step of an emulator has no identifier, phone number, or APN fields: Navixy generates the identifier.

1. Optional: in **Name (optional)**, change the name of the device, up to 255 characters.
   The field starts with the name "Emulator", the vendor, and the model, for example `Emulator Teltonika FMB920`. If you clear the field, Navixy names the device after its model and the identifier that it generated.
2. In **Route**, select the city where the emulator drives.
   The routes are in Berlin, Chicago, Dubai, London, Los Angeles, Madrid, Mexico City, New York, Paris, São Paulo, Singapore, Sydney, Tokyo, and Toronto. If you don't select a route, the field shows "Select a route".
3. Optional: under **Parameters**, change the values that the emulator sends.
   The parameters depend on the model. Each parameter has the name that IoT Logic shows for it, such as `speed` or `din1`.

<figure><img src="../.gitbook/assets/device-management-emulator-details.png" alt="The Details step of the Create device page with the Emulator setup, for the Teltonika FMB920 model. The Name (optional) field has the default name Emulator Teltonika FMB920, and the Route field has Berlin, Germany. Under Parameters, the Ranges group has a Min and a Max field for each parameter, with the default values. The first parameters are altitude, satellites, speed, battery_level, battery_voltage, board_voltage, analog1, and impulse_counter1. The list continues when you scroll. Back and Create buttons are at the bottom."></figure>

The parameters are in up to three groups:

- **Ranges**: in **Min** and **Max**, enter the lowest and the highest value. Each message has a value between them, which changes gradually from message to message. The values have as many decimal places as the **Min** and **Max** values.
- **Inputs and outputs**: in **Time on, %**, enter the share of time that the parameter is on, from 0 to 100. It turns on and off in cycles of a few minutes. The group has the inputs and outputs of the device, and other parameters that are either on or off, such as `ignition`.
- **Starting values**: in **Value**, enter the value that the parameter has when the emulator starts. The mileage then grows as the emulator drives.

If you don't change a parameter, the emulator uses its default value. The table shows the usual default values of common parameters. The form shows only the parameters of the model that you selected, with their default values:

| Parameter | Group | Default |
|---|---|---|
| `speed`, km/h | **Ranges** | 0 to 60 |
| `altitude` | **Ranges** | 0 to 150 |
| `satellites` | **Ranges** | 6 to 14 |
| `gsm_signal_level` | **Ranges** | -89 to -51 |
| `board_voltage` | **Ranges** | 12 to 14.4, or 12,000 to 14,400 for Queclink models, which send millivolts |
| `battery_level`, % | **Ranges** | 20 to 100 |
| `din1`, `din2`, `dout1`, `dout2` | **Inputs and outputs** | 50 |
| `hw_mileage`, km | **Starting values** | 12,000 |

The form checks each row when you leave it:

- "Enter a value" or "Enter the minimum and the maximum": a field of the row is empty.
- "Enter a number": a field has something other than a number.
- "The minimum can't be greater than the maximum": the **Min** value is greater than the **Max** value.
- "Enter a value between 0 and 100": the **Time on, %** value is out of range.

Navixy checks the values again when you click **Create**. The accepted values depend on the parameter and on the model. For example, `satellites` accepts whole numbers from 0 to 255, `battery_level` accepts 0 to 100, and `speed` accepts 0 to 6553.5. If a value isn't accepted, the form shows "The platform didn't accept the parameter values. Check them and try again." and marks the row.

If the routes don't load, the form shows "Failed to load routes." If the parameters don't load, it shows "Failed to load emulator parameters." Click **Try again** to load them again. You can't create the emulator until both load. If the model has no parameters that you can change, the form shows "This model has no parameters that you can change. The emulator will use the default values."

### Check the IMEI

Check the IMEI, the device factory ID of a Suntech device, or the device identifier of an NGP device before you click **Create**. To correct a wrong IMEI or identifier later, you delete the device and create it again: see [Delete a device that doesn't connect](#delete-a-device-that-doesnt-connect).

## 4. Create the device

1. Click **Create**.
   The device page opens, with **Awaiting connection** next to the name of the device. With automatic setup, Navixy shows "Device created. Configuration SMS queued." With manual setup, it shows "Device created. Waiting for the device to connect." With an emulator, it shows "Device created. The emulator will start sending data in a few seconds."
2. With manual setup, set the server address, the port, and the APN of the mobile carrier on the device.
   Use the configuration tool or the SMS commands of the manufacturer, for example Teltonika Configurator. The device page shows the server address and the port under **Manual setup**.
   For an NGP device, set up your device or system as the [NGP 4.0 pages](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/getting-started) describe.

If you started from an asset, Navixy shows the same message and closes the panel. No device page opens, and the **Device** field of the asset shows the new device. If the field already had a device, the new device replaces it. Click **Save** to save the asset. To follow the connection, go to **Devices** and click the device.

If a field is missing or has the wrong format, the form shows the error under the field and doesn't create the device. For example, an IMEI that doesn't have 15 digits shows "Use 15 digits". A device factory ID that doesn't have 6 to 10 digits shows "Use 6 to 10 digits". The **Device identifier** field accepts no more than 64 characters. A phone number that is too short or too long shows "Use 5 to 20 digits". If an APN field has an error, **GPRS settings** expands so you can see it.

{% hint style="warning" %}
**If Navixy refuses to create the device**

The following messages mean that the phone number or the device is already in use. Each shows under its field:

- "This phone number is already in use": a device already uses this SIM card, in this workspace or in any other. Check the phone number. If the SIM card moved from another device in your workspace, delete that device first. The form checks the number when you leave the **Phone number** or the **IMEI** field, so this message can show before you click **Create**.
- "A device with this IMEI is already on the platform": the IMEI belongs to a device that is already connected, or to a device in another workspace. Check the IMEI on the device label.
- "A device with this factory ID is already on the platform": the device factory ID of a Suntech device belongs to a device that is already on the platform, in any workspace and with any status, also one that is still awaiting connection. Check the device factory ID on the device label.
- "A device with this identifier is already on the platform": another device already has this identifier. That device can be in any workspace and have any status, also awaiting connection. Check the ID of the device. For an NGP device, check the identifier against the `device_id` that your device or system sends.
{% endhint %}

## 5. Wait for the device to connect

While the device waits for its first data, **Awaiting connection** shows next to its name on the device page, and in the **Last activity** column of the **Device list**.

The device page shows how the device gets its settings:

- With automatic setup, the **Automatic setup** section says that the configuration SMS is queued, and shows the time left until you can try again. The SMS usually arrives in 1–2 minutes. It sets the APN in the device and the address that the device sends its data to.
- With manual setup, **Manual setup** shows the server address and the port to set on the device, and "Waiting for the device to connect…".
- With an emulator, the page has no setup section.

Under it, **Connection progress** shows the three steps of the connection:

| Step | Automatic setup | Manual setup | Emulator |
|---|---|---|---|
| **Registered** | "Device added to the platform", with the time when you created the device | The same | The same |
| **Configured** | "Configuration SMS queued", with the APN you entered | "Server address and port set on the device manually", with the server address and the port | "Emulator started in {route}", for example "Emulator started in Berlin, Germany" |
| **Connected** | "Waiting for the first data from the device" | The same | The same |

With manual setup, Navixy can't see the settings of the device, so it marks **Configured** as done as soon as you create the device. The device connects only after you set the server address, the port, and the APN on it.

The device connects when it's powered on, within cellular coverage, and has its settings. When the first data arrives, **Awaiting connection** disappears, and **Last activity** shows when the device sent its data. If the device page is open at that moment, **Connected** changes to "Device connected", and the page shows **Device connected**: "The device is connected and sending data. It's ready to use." If you open the page later, it shows the device without the connection progress.

An emulator sends its first data a few seconds after you create it, and then a message every 10 seconds and at each turn of the route. Navixy processes this data like the data of any other device. The emulator keeps sending data until you delete it.

<figure><img src="../.gitbook/assets/device-management-emulator-connected.png" alt="The device page of the emulator Emulator Teltonika FMB920 after its first data arrived. The details show the model, the generated device identifier, no phone number, and Just now as the last activity. A green Device connected panel says that the device is connected and sending data. Connection progress shows three completed steps: Registered, Device added to the platform; Configured, Emulator started in Berlin, Germany; and Connected, Device connected. The Device deletion section with the Delete device button is at the bottom."></figure>

## If the device is already on the platform

A device can already be in your workspace without being connected: it isn't set up yet, or it's still awaiting connection. If you enter the IMEI of such a device, **Create** opens a dialog with the name of that device: **Update the "{title}" device?**. Navixy then updates that device instead of creating a second one.

* To update that device, click **Update device**.
  Navixy shows "Device updated. Configuration SMS queued." with automatic setup, or "Device updated. Waiting for the device to connect." with manual setup.
* To go back to the form, click **Cancel**.

The device takes the model you selected and the details you entered. It also takes the setup you chose, so you can change the setup of a device that hasn't connected yet. If you leave **Name (optional)** empty, the device keeps the name it already has. You need permission to change that device.

If Navixy hasn't sent the earlier configuration SMS of the device yet, it cancels that SMS.

The dialog opens only for a model with the **IMEI** field. A Suntech device, a device with a vendor ID, or an NGP device can't be updated this way. Instead, the form shows the message about the device factory ID or the identifier. To set up such a device again, for example with the other setup, [delete it](#delete-a-device-that-doesnt-connect) first, and then create it again.

## If the device doesn't connect

If a GPS device sends no data within 2 minutes after you create it, its page shows "Device not connected". Under it, the page lists possible causes in groups. Expand each group to see its causes.

"Device not connected" doesn't mean that Navixy failed to create the device. The page keeps checking until the device connects. Until it does, the device stays **Awaiting connection**.

### If a device with manual setup doesn't connect

The page shows two groups of causes, **Device** and **SIM card**. Navixy can't check these causes or change the settings of the device. The causes are the following:

- **Server settings:** The server address or the port isn't set on the device, or has a typo. Compare them with the values under **Manual setup** on the device page.
- **APN:** The APN isn't set on the device. Set the APN of the carrier together with the server address and the port.
- **Power:** The device is powered off, or its battery is empty.
- **Sleep mode:** Sleep mode or power saving is on, so the device connects rarely or on a schedule.
- **Stored data:** The device keeps its data in its internal memory and sends it later.
- **Firmware:** The firmware is out of date. Update it to the latest version.
- **SIM card plan:** The plan doesn't include mobile data.
- **PIN code:** The SIM card asks for a PIN code. Turn the PIN off.
- **Roaming:** The SIM card is roaming while data roaming is off.
- **Carrier:** The carrier blocks connections to the platform server.

Fix the causes that apply. You don't need to create the device again: the device connects as soon as it can reach Navixy.

For an NGP device, check what your device or system sends: see [Error handling](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/getting-started#error-handling) in the NGP 4.0 guide.

### If a device with automatic setup doesn't connect

{% hint style="info" %}
Automatic setup is coming soon. This section applies to devices created with it.
{% endhint %}

The page shows three groups of causes: **Device**, **SIM card**, and **Platform**. The causes in the **Device** and **SIM card** groups are on the device or with the mobile carrier. Navixy can't check them or change the settings of the device. These causes are the following:

- **Power:** The device is powered off, or its battery is empty.
- **Sleep mode:** Sleep mode or power saving is on, so the device connects rarely or on a schedule.
- **Cold start:** The first search for satellites after a cold start can take up to 15 minutes under an open sky. Give a new device that time before you change anything.
- **SMS password:** The device has an SMS password that isn't the default password, so it rejects the configuration commands. Remove the password on the device, for example in Teltonika Configurator, and send the settings again.
- **Time zone:** The time zone of the device isn't UTC, so its data arrives with an out-of-date time and is left out of the track.
- **Stored data:** The device keeps its data in its internal memory and sends it later.
- **Firmware:** The firmware is out of date. Update it to the latest version.
- **SIM card plan:** The plan doesn't include SMS or mobile data. Also check that the SIM card still has mobile data and balance left.
- **PIN code:** The SIM card asks for a PIN code. Turn the PIN off.
- **Roaming:** The SIM card is roaming while data roaming is off.
- **Carrier:** The carrier blocks connections to the platform server, or it shut down the network standard that the device uses, such as 2G or 3G, in this region.

The **Platform** group lists the reasons why the configuration SMS might not reach the device. "Configuration SMS queued" doesn't confirm that the SMS was sent. Three of the reasons are settings of your installation of Navixy: the SMS gateway isn't configured, the daily SMS limit is reached or the SMS balance is too low, or the platform doesn't send default settings. Report them to your service provider or Navixy support. The fourth reason is an SMS that was lost on the way: **Try again** sends the SMS again.

Other settings on the device can also make it reject the configuration SMS. Navixy sends the SMS with an empty SMS login and password, so a device that has its own SMS login rejects it. A device that accepts SMS only from authorized phone numbers rejects it too. For most Teltonika models, the SMS starts with two spaces: the empty login and the empty password. If a carrier or an SMS gateway between Navixy and the device removes these spaces, the device can reject the command.

To check the causes and try again, follow these steps:

1. In **Devices**, click the device.
2. Expand each group and check its causes.
   For example, check that the device is powered on and that the SIM card plan includes SMS and mobile data. Also check that the SIM card doesn't ask for a PIN code.
3. Fix the causes that apply.
4. Click **Try again**.
   The **Create device** page opens on the **Details** step, with the details you entered before.
5. Correct the phone number or the APN settings, if they were wrong.
6. If the carrier uses an APN password, enter it again in **APN password (optional)**.
7. Click **Create**.
   Navixy shows "Device updated. Configuration SMS queued." It queues the configuration SMS again, and the 2-minute wait starts again.

If the model of the device is no longer supported, the **Create device** page stays on the **Model** step and shows "This model is no longer available."

If the device can't receive the configuration SMS, set it up by hand instead. Point to **Create device**, click **Manual setup**, and create the device again with the same IMEI. See [If the device is already on the platform](#if-the-device-is-already-on-the-platform).

### If an emulator doesn't send data

If an emulator sends no data within 2 minutes after you create it, its page shows no causes and no **Try again**. It shows **Device deletion** with the **Delete device** button. Delete the emulator, and then create it again. If the new emulator doesn't send data either, ask [your service provider or Navixy support](../who-manages-your-workspace.md).

### Delete a device that doesn't connect

If the device still doesn't connect, you can delete it. **Delete device** shows on the device page 2 minutes after you create the device.

1. Click **Delete device**.
2. Select the **I understand that this action can't be undone** check box.
3. Click **Delete device**.

Navixy shows "Device deleted" and returns you to the **Device list**. Navixy deletes the device from the platform, and the device stops reporting. Its phone number and its IMEI, the device factory ID of a Suntech device, or the device identifier of an NGP device become available again. You can create the device again later, in this workspace or in any other. If the device is in an optional device field of an asset, Navixy clears that field. You can't undo the deletion.

You can't delete a device that an IoT Logic flow uses. Remove the device from every **Data Source** node that has it, or delete the flow, and then delete the device. If you try while a flow still uses the device, the deletion fails with the message "Failed to complete the action. Try again." You also can't delete the device while it's in a required device field of an asset or a geo object: assign another device to the field first.

To correct a wrong IMEI, delete the device, and then [create it](#id-1.-start-creating-the-device) again with the correct IMEI.

## Next steps

- [Manage devices](manage-devices.md)
- [Assets](../bdr/assets/README.md): assign the device to the vehicle or the equipment it tracks
