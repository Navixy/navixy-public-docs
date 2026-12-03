---
description: >-
  Ask AI Assistant in Tracking or Business Data Repository where your assets
  are, what they did, and what their sensors show, or have it prepare an asset.
tags:
  - reference
  - beta
---

# AI Assistant in Tracking and Business Data Repository

Ask where your assets are, which of them are moving or offline, or how a truck's fuel level changed yesterday. The answer comes with a map, a trip timeline, or a chart. Navixy AI Assistant in [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) and [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr) answers from the live data of your workspace. It can also prepare a new asset or a new asset type, which you then create with one click.

The assistant is the same in both products. It answers the same questions, and your conversations and the facts that it remembers are the same in Tracking and in Business Data Repository.

{% hint style="info" %}
**Access**

Anyone who can open Tracking or Business Data Repository can use the assistant. The assistant shows only the assets, devices, and data that your roles let you see.
{% endhint %}

<figure><img src="../.gitbook/assets/assistant-bdr-panel.png" alt="The AI Assistant window, open over the whole screen. The conversation list on the left has the New conversation button, the memory button, and one conversation. The main area answers the question Where are my assets? An Assets card has refresh and full-screen buttons, a map with some of the assets, and a list of the assets on two pages. Each asset in the list shows its motion status and a details button. Under the card, the assistant says in text how many assets there are, where they are, and which of them are offline, followed by the buttons to rate the answer. The question box at the bottom has the suggestions and dictation buttons, the limit indicator, and the send button."><figcaption><p>AI Assistant answers where your assets are</p></figcaption></figure>

Here's what you can do:

* Learn which questions the assistant answers in [Questions that the assistant answers](#questions-that-the-assistant-answers).
* Pick a question that the assistant is guaranteed to answer in [Suggested questions](#suggested-questions).
* Have the assistant prepare a new asset or type in [New assets and types](#new-assets-and-types).
* Learn what data the assistant reads in [What the assistant can see](#what-the-assistant-can-see).
* Continue or delete a conversation in [Conversations](#conversations).
* Make the assistant remember your units or your names for assets in [Memory](#memory).
* Check how much you can ask in [Limits](#limits).
* Dictate a question instead of typing it in [Dictation](#dictation).
* Find what to do when the assistant doesn't answer in [Messages in the assistant window](#messages-in-the-assistant-window).

To open the assistant, click <img src="../.gitbook/assets/icons/ai-assistant.svg" alt="AI Assistant" data-size="line"> on the right edge of the window in Tracking or in Business Data Repository. The assistant opens over the whole window. To close it, click <picture><source srcset="../.gitbook/assets/icons/close-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/close.svg" alt="Close" data-size="line"></picture> at the top of the window.

The first time that you open the assistant in a workspace, it shows **Before you start**. This screen explains how the assistant handles your messages and data, and which information not to share in the chat. It shows again when the terms change. To start, check **I understand the risks and accept them** and click **Continue**.

## Questions that the assistant answers

The assistant answers questions about the assets of your workspace based on their live data. Enter a question in the box at the bottom of the window and press Enter. To start a new line instead, press Shift+Enter. To bring back your last question, press the Up arrow key in the empty box.

The assistant answers in a few sentences and shows the details next to the answer:

| You ask about | The assistant shows |
| --- | --- |
| Where an asset is, or where all your assets are | A map of the assets and a list that shows each asset's motion status |
| Which assets are moving, parked, or offline right now | The same map and list with the matching assets only |
| Which assets have been offline since a time, such as yesterday, or which asset has been offline the longest | Up to 5 assets by name and how many assets match |
| Which assets haven't moved for a time, such as 3 days | Up to 5 assets by name and how many assets match |
| The trips and stops of one asset, or of up to 20 assets | A trip timeline with the routes on a map, grouped by asset |
| The current fuel level, temperature, ignition, voltage, or odometer of an asset | A card with the current readings that updates every 10 seconds |
| How a sensor reading changed over a period, such as the fuel level, a temperature, or the voltage | The readings in text or a chart |
| Which assets are in a geo object, such as a depot | Up to 5 assets by name and how many assets are inside |
| The assets of an asset group | The same answer as for other assets, for the assets of that group only |
| Harsh acceleration, harsh braking, harsh turns, and SOS events of some assets or of the whole fleet | The events on a map and in a list, the latest first |
| A chart, such as the mileage per day or the assets by motion status | A bar, line, or pie chart |

To see the details of an asset, click <picture><source srcset="../.gitbook/assets/icons/info-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/info.svg" alt="Show details" data-size="line"></picture> next to it in the list. The details show its connection status, motion status, and coordinates. To see the current readings of its device, such as the fuel level, click **Readings**. To ask for the asset's trips, click **Trip history**.

To see the map or a trip timeline on the whole window, click <picture><source srcset="../.gitbook/assets/icons/open_in_full-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/open_in_full.svg" alt="Expand to full screen" data-size="line"></picture> on its card. To go back, click <picture><source srcset="../.gitbook/assets/icons/close-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/close.svg" alt="Return to the conversation" data-size="line"></picture>. To zoom a map in the conversation, press Ctrl, or ⌘ on a Mac, and turn the mouse wheel. On the whole window, the mouse wheel alone zooms the map.

For example, you can ask:

* Which assets have been offline since yesterday?
* Show the trips of Truck 7 yesterday.
* How did the fuel level of Truck 7 change this week?
* Which assets are at the Main depot?
* Were there any SOS events this week?
* Show a chart of the mileage per day of Truck 7 for the last week.

You can get the data as a table instead of a card or a chart. Ask for it in the question, for example "Show the current readings of all trucks as a table." To see the values of a chart as a table, click <picture><source srcset="../.gitbook/assets/icons/table_chart-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/table_chart.svg" alt="Show as table" data-size="line"></picture> on the chart.

When you name an asset, the assistant finds it by a part of its name or its license plate. If several assets match, the assistant shows them in a list and asks which asset you mean. Click the asset in the list to continue.

The assistant answers in the language of your last question, and gives times in your time zone. A period such as "yesterday" runs from 00:00 to 24:00 in your time zone. A question about trips that names no period covers the last two days.

The assistant answers only about your fleet and Navixy. When you ask about something else, such as the weather, the assistant says that it can't help with it and suggests what it can do. When you ask for something that it can't do, such as sending a command to a GPS device, the assistant says so.

## Suggested questions

The assistant keeps a list of questions that it's guaranteed to answer. To see it, click <picture><source srcset="../.gitbook/assets/icons/lightbulb-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/lightbulb.svg" alt="Show suggestions" data-size="line"></picture> in the question box.

The list groups the questions by topic: location, status, trips, device events, sensor readings, charts, new assets, and memory. To choose a question, use the Up and Down arrow keys, then press Tab to put it in the box. Some questions have a placeholder, such as "asset name or license plate." Replace it with your text. Press Esc to close the list.

The list also opens while you type, with the questions that match your text. To open the whole list, press the Down arrow key in the empty box.

A new conversation also offers 4 questions under **Ask about your assets**. Click one of them to send it.

## New assets and types

The assistant can prepare a new asset, an asset type, or a geo object type. It never creates anything by itself: you check the draft and click **Create**.

When you ask for a new asset, the assistant shows a form under its answer. For example, ask "Add a new asset Truck 12 with the license plate AB 1234." The assistant picks the asset type, and asks which type you mean when your question doesn't make it clear. You can fill in or correct the fields in the form. The form warns you when another asset has the same name or license plate. After you click **Create**, the form says that you created the asset and offers **Show asset**.

If the assistant fills in a field that the form doesn't show, the form lists that field. Such fields aren't saved with the asset: set them in Business Data Repository after you create the asset. If the asset type has a required field that the form can't fill in, the form asks you to create the asset in Business Data Repository instead.

To get an asset type or a geo object type, ask for it and name its fields. For example: "Create an asset type Trailers with the fields Axle count and Last inspection date". The assistant shows a draft of the type under its answer. You can't edit the draft itself. To change it, ask the assistant, for example "Add the field Owner", and the assistant shows a new draft.

A type draft has only the fields that you named. A field in a draft can be Text, Text area, Integer, Decimal, Checkbox, Date, Date and time, Dropdown, or Dropdown with multiple choice. An asset type can also have a Device field. A field can be required. A draft can't have other fields, such as a field that refers to a geo object or stores a shape on the map. Add them in Business Data Repository after you create the type.

If a draft has errors, it says so, and you can't create the type from it. Ask the assistant to fix the draft.

## What the assistant can see

The assistant works with your own access. It reads only the assets, devices, and data that your roles let you see. Navixy checks your access every time the assistant reads data. When your roles show only some of the workspace's assets, the cards, lists, and timelines say so. To learn more about roles, see [Users and roles](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) in the Console documentation.

The assistant works in the workspace that you have open. When the data belongs to a product that isn't turned on for your workspace, such as Tracking, the assistant says so.

The assistant reads a limited amount of data for one question:

* For a question about which assets are offline, aren't moving, or are in a geo object, the assistant reads up to 1,000 assets. If your workspace has more, the answer says how many assets the assistant checked, for example 1,000 of 1,240.
* Readings over a period come only from the time when the asset moves.
* For harsh driving and SOS events, the assistant reads a period of up to 31 days. For a question about the whole fleet, it reads the first 50 assets with a device by name and says how many assets it checked. Speeding isn't one of these events. The answer shows up to 200 events, and leaves out the events that have no position.
* A trip timeline shows up to 20 assets.
* A chart of trips shows up to 50 assets and a period of up to 400 days.
* A chart of speed over time shows up to 5 assets and a period of up to 7 days.
* A chart of sensor readings shows up to 5 assets and a period of up to 31 days.
* A chart of the current speed or the motion status of your assets shows up to 1,000 assets.
* A chart has up to 8 series, such as 8 assets. In a chart of trips by asset, the assets after the eighth are added up under **Other**.

## Conversations

The assistant keeps your conversations, and you can continue any of them later. A conversation belongs to you and to one workspace, and no one else can read it.

The list under **New conversation** shows your 50 latest conversations in the workspace. A conversation is named after its first question. Click a conversation to open it.

In a long conversation, the assistant reads only the last 40 messages. For a new topic, start a new conversation.

You can also do the following:

* To start a new conversation, click **New conversation**.
* To delete a conversation, point to it and click <picture><source srcset="../.gitbook/assets/icons/delete-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/delete.svg" alt="Delete conversation" data-size="line"></picture>, then confirm. You can't undo it.
* To stop an answer, click <picture><source srcset="../.gitbook/assets/icons/stop-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/stop.svg" alt="Stop response" data-size="line"></picture> in the question box.
* To rate an answer, click <picture><source srcset="../.gitbook/assets/icons/thumb_up-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/thumb_up.svg" alt="Mark as helpful" data-size="line"></picture> or <picture><source srcset="../.gitbook/assets/icons/thumb_down-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/thumb_down.svg" alt="Mark as not helpful" data-size="line"></picture> under it. After you click <picture><source srcset="../.gitbook/assets/icons/thumb_down-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/thumb_down.svg" alt="Mark as not helpful" data-size="line"></picture>, you can also add a comment of up to 2,000 characters and click **Send**. To remove your rating, click it again.

Navixy deletes the messages of a conversation 90 days after they were sent. Navixy deletes a conversation that has no new messages for 90 days.

## Memory

The assistant can remember facts that you give it and use them in all your conversations in the workspace. For example, it can remember the units that you use, your favorite assets, other names for your assets, and short notes. To make the assistant remember a fact, say so, for example "Remember that I measure distances in miles". The assistant saves only what you ask it to remember.

To see what the assistant remembers, click <picture><source srcset="../.gitbook/assets/icons/psychology-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/psychology.svg" alt="Show memory" data-size="line"></picture> next to **New conversation**. To delete a fact, click <picture><source srcset="../.gitbook/assets/icons/delete-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/delete.svg" alt="Delete from memory" data-size="line"></picture> next to it, then confirm. You can't undo it. You can also ask the assistant to forget a fact.

The assistant remembers up to 50 facts for you in a workspace, each up to 200 characters long. When you ask it to remember more, the assistant asks which facts to forget first.

Navixy deletes a fact that hasn't changed for 90 days, unless you have a conversation in the workspace that changed in the last 90 days.

## Limits

A question can be up to 4,000 characters long. The assistant answers one question at a time. To ask the next question, wait for the answer or stop it.

The assistant has a daily limit for each person in a workspace, and a limit for the whole workspace. The limit counts the work that the assistant does to answer, not the number of questions. A question about many assets uses more of the limit than a short question.

To see how much of the limit you and your workspace used, point to the limit indicator in the question box. When you're close to the limit, the window says so. When you reach it, the window says when you can ask again. The limit resets at 00:00 UTC.

One answer can take up to 3 minutes. If the assistant doesn't answer in that time, the window says that it failed to get a response.

## Dictation

You can dictate a question instead of typing it. Click <picture><source srcset="../.gitbook/assets/icons/mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/mic.svg" alt="Dictate a message" data-size="line"></picture> in the question box and speak. To finish, click <picture><source srcset="../.gitbook/assets/icons/stop_circle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/stop_circle.svg" alt="Stop recording" data-size="line"></picture>. A recording stops by itself after 60 seconds. The text appears in the box, where you can change it before you send it.

Speak in the language of your browser. The assistant uses that language to turn speech into text. You can dictate up to 30 minutes in a day in a workspace. The limit resets at 00:00 UTC.

When Navixy can't turn your speech into text, your browser does it for the next 5 minutes, if the browser can.

## Messages in the assistant window

When the assistant doesn't answer, the window shows one of the following messages:

| Message | What to do |
| --- | --- |
| "Failed to get a response." | Click **Retry**. If the message appears again, ask a shorter question, for example about fewer assets or a shorter period. |
| "Failed to send the message. Try again." | Send the question again. |
| "You're close to the daily AI Assistant limit." | Keep asking. When you reach the limit, the assistant stops answering until the time that the window shows. |
| "Daily AI Assistant limit reached" | Wait until the time that the window shows and ask again. |
| "No connection to AI Assistant. Reconnecting…" | Wait. The window connects again by itself. If the message stays, check your internet connection. |
| "Failed to load AI Assistant. Reload the page and try again." | Reload the page and open the assistant again. |
| "Failed to load conversations." | Close the assistant and open it again. |
| "Failed to show the result." | Click **Retry**. |
| "Failed to stop the response." | Click <picture><source srcset="../.gitbook/assets/icons/stop-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/stop.svg" alt="Stop response" data-size="line"></picture> again. |
| "Failed to send feedback." | Rate the answer again. |
| "Failed to load memory items." | Close the memory list and open it again. |
| "Failed to delete the memory item." | Delete the fact again. |
| "Failed to open the conversation." | Click the conversation again. |
| "Failed to delete the conversation." | Delete the conversation again. |
| "Failed to save your consent. Try again." | Click **Continue** again. |
| "Conversation not found" | The conversation was deleted. Click **New conversation**. |

When dictation doesn't fill in the question, the window shows one of the following messages:

| Message | What to do |
| --- | --- |
| "Allow microphone access in your browser to dictate messages." | Allow the microphone for Navixy in your browser's site settings, then dictate again. |
| "Microphone not found" | Connect a microphone, then dictate again. |
| "Failed to recognize speech. Try again." | Speak closer to the microphone, and check that the microphone isn't muted. |
| "Voice input doesn't support your browser's language." | Type the question, or change your browser's language. |
| "Speech recognition is unavailable. Dictate the message again to use your browser's speech recognition." | Dictate the question again. |
| "Daily voice input limit reached" | Type the question or dictate again after the time that the window shows. |

## See also

* [Users and roles](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles): Learn how roles decide which assets and data you can see.
* [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking): Learn how to follow your assets on the map and look at their trips.
* [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr): Learn how to work with assets, asset types, and geo objects.
