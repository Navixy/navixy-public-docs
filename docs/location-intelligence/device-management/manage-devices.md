---
description: >-
  How to find a device, rename it, tag it, change its phone number or APN,
  and delete it.
tags:
  - how-to
  - beta
---

# Manage devices

{% hint style="info" %}
**Access**

Each task on this page needs a role that allows it. For example, to rename a device, your role must let you view and edit devices. See [Access to Device management](README.md#access-to-device-management).
{% endhint %}

## Find a device

The **Device list** in Device management shows every device in your workspace. Search finds a device by its name, its device identifier, or the phone number of its SIM card. You can enter a phone number with spaces, brackets, dashes, or a plus sign.

1. Go to **Device management**.
2. In the search field, enter the name of the device, its device identifier, such as the IMEI, or its phone number.
3. Click the device.
   The device page opens.

When you search, the list shows how many devices match next to the search field, for example "Found: 3". If nothing matches, the list shows "No devices match your search."

Some devices are added without setup, for example through the Navixy GraphQL API. Such a device shows **Not set up** next to its name on the device page. It never went through automatic or manual setup in Device management, but it can still send data if someone configured it by hand. Its page offers only **Rename** and the **Tags** field. To set it up, create a device with its IMEI and click **Update device**: see [If the device is already on the platform](activate-device.md#if-the-device-is-already-on-the-platform).

## Rename a device

1. In **Device management**, click the device.
2. Click **Rename**.
3. In **Name**, enter the new name.
4. Click **Save**.

## Tag a device

Tags are labels that help you sort devices, for example, Spare or Reefer. A device can have several tags. Tags belong to the workspace, not to one device. Assets and geo objects in Business Data Repository use the same tags, so a tag that you create here is available for them too.

1. In **Device management**, click the device.
2. In **Tags**, click **Add tag**.
3. Select the check box of each tag that you want. To find a tag, enter part of its name in the search field.
4. To create a new tag, enter its name in the search field. Then click the option that creates it, for example **Create the "Reefer" tag**.
   Navixy creates the tag and adds it to the device. The option doesn't show when a tag with this name already exists.

Navixy saves each change right away, so the page has no **Save** button for tags. To remove a tag, open the list of tags again and clear its check box.

You can also change the tags in the **Device list**: click the **Tags** cell of the device, and the same list of tags opens.

## Change the phone number or the APN

Automatic setup is coming soon. With automatic setup, you enter the phone number of the SIM card and the APN when you create a device. If the device sends no data within 2 minutes, you can correct them with **Resend settings**, and Navixy sends the configuration SMS again. To correct them sooner, create the device again with the same IMEI. See [If the device doesn't connect](activate-device.md#if-the-device-doesnt-connect).

With manual setup, Navixy stores no phone number and no APN for the device. You set the APN on the device itself, together with the server address and the port.

After a device with automatic setup has connected, Navixy can't change its phone number or its APN. When you replace the SIM card in a connected device, set the new APN on the device itself, for example in the configuration tool of the manufacturer. Navixy sends commands to a connected device over its mobile data connection, not by SMS, so it doesn't use the stored phone number again. The stored number stays reserved: no other device can be created with it until you delete this device.

## Delete a device

Delete a device when you stop using it, for example when you take it out of a vehicle permanently. Navixy deletes the device from the platform, and the device stops reporting. Its phone number and its IMEI, the device factory ID of a Suntech device, or the device identifier of an NGP device become available again. You can create the device again later, in this workspace or in any other.

**Device deletion** shows on the page of a device that was set up in Device management and has connected.

1. In **Device management**, click the device.
2. In **Device deletion**, click **Delete device**.
3. Select the **I understand that this action can't be undone** check box.
4. Click **Delete device**.

Navixy shows "Device deleted" and returns you to the **Device list**. You can't undo the deletion. If the device is assigned to an asset, Navixy removes it from the asset.

You can't delete a device that an IoT Logic flow uses, even a disabled flow. Remove the device from every **Data Source** node that has it, or delete the flow, and then delete the device. If you try while a flow still uses the device, the deletion fails with the message "Failed to complete the action. Try again." The same applies when the device is in a required device field of an asset or a geo object: assign another device to the field first. A device in an optional field doesn't stop the deletion: Navixy clears that field.

{% hint style="warning" %}
To move a device to another vehicle, don't delete it: [assign it to the other asset](../bdr/assets/manage-assets.md#assign-a-device-to-an-asset).
{% endhint %}

A device that is still awaiting connection has its own **Delete device** button, under "Device not connected". See [Delete a device that doesn't connect](activate-device.md#delete-a-device-that-doesnt-connect).

## Assign a device to an asset

You assign a device to an asset in Business Data Repository, from the asset. See [Assign a device to an asset](../bdr/assets/manage-assets.md#assign-a-device-to-an-asset).

To create a new device and assign it to an asset in one step, start from the asset. See [Start from an asset](activate-device.md#start-from-an-asset).
