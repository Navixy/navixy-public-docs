---
description: >-
  Ask questions about your dashboards in plain language and get the figures,
  including what changed since the previous period.
tags:
  - reference
  - beta
---

# AI Assistant in Dashboards

AI Assistant answers questions about your dashboards in plain language. For example, ask which assets are offline, which asset drove the most, or what changed since the previous period. It answers with the figures and their units. It's Navixy AI Assistant in [Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards), and it works on every dashboard. To open it, click **Ask AI**.

{% hint style="info" %}
**Access**

Anyone who can open Dashboards can use AI Assistant. It has no access settings of its own. It reads only the dashboards that your roles let you open, and only the assets and GPS devices that your roles let you see. To learn who can open Dashboards, see [Access to Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards#access-to-dashboards).
{% endhint %}

<figure><img src="../.gitbook/assets/dashboards-ask-panel.png" alt="The Live status dashboard in Dashboards, with the AI Assistant panel open next to it. The dashboard shows tiles for all assets and for the online, offline, and never reported ones, the Connection status panel, and the Top 10 assets by offline time panel. The AI Assistant panel offers two example questions: Which assets are offline, and Which values are unusual on this dashboard. The question box is at the bottom of the panel."><figcaption><p>The AI Assistant panel next to the Live status dashboard, with its example questions</p></figcaption></figure>

Here's what you can do:

* Ask about the dashboard on screen or another dashboard, in [Questions that AI Assistant answers](#questions-that-ai-assistant-answers).
* See the panels, figures, and maps that a response shows, and open a proposed report, in [What a response shows](#what-a-response-shows).
* Compare a period with the period before it, in [Comparison with the previous period](#comparison-with-the-previous-period).
* Learn which data AI Assistant doesn't read, in [What AI Assistant doesn't read](#what-ai-assistant-doesnt-read).
* Continue or start a conversation, in [Conversations](#conversations).
* Check how many questions you can ask, in [Limits](#limits).
* Speak a question instead of typing it, in [Voice input](#voice-input).
* Find what to do when AI Assistant shows a message, in [Messages in the AI Assistant panel](#messages-in-the-ai-assistant-panel).

To open AI Assistant, click **Ask AI** on any dashboard. The **AI Assistant** panel opens next to the dashboard on a screen 1,664 pixels wide or more. On a narrower screen, the panel covers part of the dashboard, and on a phone it fills the screen. To close it, click **Ask AI** again or press Esc. You can drag the edge of the panel to make it wider or narrower, and your browser keeps that width.

The first time that you open the panel, it shows the notice **Ask AI and your data**. The notice says that AI Assistant sends your questions and the account data that it needs to answer them. The notice links to the privacy policy. Click **Continue** to start asking. **Decline** closes the panel, and the notice shows again the next time that you open it. After you click **Continue**, the notice doesn't show again in Dashboards or Reports, in any workspace, until Navixy changes the notice.

## Questions that AI Assistant answers

AI Assistant answers from your dashboard panels, with the same figures that the panels show you. It reads only the dashboards that your roles let you open, and only the assets and GPS devices that your roles let you see.

AI Assistant knows which dashboard is on screen and which period it shows. A question that names no dashboard or period is about the dashboard and the period on screen. You can also name another dashboard or another period, for example, "Which assets drove the most on Trips over the last 7 days?"

For example, you can ask:

* How many assets are online right now?
* Which assets haven't reported for the longest time?
* Which asset drove the most in the last 14 days?
* How long does a trip take on average?
* Which assets have weak batteries?

A new conversation offers example questions for the dashboard on screen. Click an example to put it in the question box, then edit it or send it.

Above the response's text, the panel names who answered, for example **Fleet manager** or **Analyst**.

In the response's text, each figure has its unit: km, km/h, V, or %. AI Assistant gives an altitude in m, and a latitude, longitude, or heading in °. A count or a number, such as engine RPM, has no unit. It gives a duration in hours as a decimal number, such as 134.37 h. On the dashboard, the same duration shows as 134 h 22 min.

AI Assistant names assets as the dashboards do. For the [panels without data](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/conditions#panels-without-data) on the Fleet health dashboard, such as **Fault code events**, AI Assistant says that the panel has no data, rather than giving 0.

AI Assistant says what changed, where, and by how much. It doesn't say why a value changed, because the dashboards record no causes.

From a table with one row for each asset, such as **Fleet details**, AI Assistant reads the first 50 rows and counts the remaining rows. For one question, it reads up to 5 dashboards or periods. For more dashboards or periods, ask several questions.

## What a response shows

Under its text, a response can show up to 4 of the following:

* A dashboard panel, as it looks on the dashboard. Under the panel, the response shows the dashboard's name. On Trips and Fleet health, it also shows the dates that the panel covers.
* Figures that no dashboard panel shows, such as a comparison of two periods. AI Assistant shows them as a tile, a chart, or a table. As on a dashboard panel, you can download the rows as a file.
* A map of the assets that the response names, with their latest positions.

To open the dashboard for a panel's period, click **Open**. When the dashboard is on screen with another period, the button is **Apply**, and it switches the dashboard to the panel's period. A panel from the dashboard and period on screen has no button, and neither does the panel of the earlier period in a comparison.

A dashboard panel in a response shows current data, read with your access. After a reload or on a later day, it can show other figures than the response's text.

A response can also propose a report in [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports), with the report type, the period, and the assets. Click **Open report** to open the report in Reports, in a new browser tab. To learn how AI Assistant works in Reports, see [AI Assistant in Reports](reports.md).

## Comparison with the previous period

AI Assistant compares a period with the period of the same length just before it. For example, it compares the last 7 days with the 7 days before them. For a comparison, AI Assistant reads the dashboard twice: once for the period and once for the period before it.

Every period on a dashboard ends now, so the last 24 hours are part of the last 7 days. For this reason, AI Assistant compares a period with the period before it, and not with a longer period that contains it.

The Live status dashboard shows the current moment and has no periods. AI Assistant gives the current Live status figures and doesn't compare them with an earlier time.

## What AI Assistant doesn't read

AI Assistant reads the **Latitude** and **Longitude** columns of **Fleet details**, so it can give an asset's latest position. It leaves out this data:

* The **Geo objects** panel of Live status
* The **Address** and **Current geo object** columns of **Fleet details**
* The **SOS events** and **Seatbelt violations** panels of the Fleet health dashboard
* **Asset trip details** on the Trips dashboard, the list of single trips with their start and end positions

To see an asset on the map, use [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking). To look up single trips, use [Asset trip details](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/trips#asset-trip-details) or [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports).

## Conversations

AI Assistant keeps your conversation while you work in the same browser tab. You can switch dashboards, close the panel, or reload the page, and the conversation stays. A new browser tab, another browser, or another workspace starts a new conversation. A conversation belongs to you and to one workspace, and no one else can read it.

To start over, click <picture><source srcset="../.gitbook/assets/icons/dashboards-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-add.svg" alt="New conversation" data-size="line"></picture> at the top of the panel. AI Assistant keeps a conversation for 30 days after its last question.

## Limits

By default, AI Assistant answers up to 50 of your questions in a workspace in 24 hours. A workspace can have a different limit, which applies to each person in it. Dashboards counts your questions separately from [AI Assistant in Reports](reports.md). The count includes every question that you sent in the last 24 hours. When you reach the limit, AI Assistant tells you to try again later. You can ask again when the earliest of those questions is more than 24 hours old.

AI Assistant answers one question at a time, and a question can be up to 2,000 characters long. One question can take up to 3 minutes. If AI Assistant doesn't respond in that time, the panel says that it failed to get a response.

## Voice input

You can speak a question instead of typing it. Click <picture><source srcset="../.gitbook/assets/icons/dashboards-mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-mic.svg" alt="Speak a question" data-size="line"></picture>, speak for up to 30 seconds, and click <picture><source srcset="../.gitbook/assets/icons/dashboards-stop-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-stop.svg" alt="Stop recording" data-size="line"></picture>. AI Assistant adds the text to the question box, and you can edit it before you send it. Press Esc to cancel a recording.

You can speak in English, Russian, or Spanish. Choose the language in the menu next to <picture><source srcset="../.gitbook/assets/icons/dashboards-mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-mic.svg" alt="Speak a question" data-size="line"></picture>, and your browser keeps your choice.

A phrase is one recording. AI Assistant transcribes up to 100 of your phrases in a workspace in 24 hours. Navixy keeps only each phrase's length, in seconds, not the recording or its text.

## Messages in the AI Assistant panel

When AI Assistant can't respond, or can't show or save its notice, the **AI Assistant** panel shows one of the following messages:

| Message | What to do |
| --- | --- |
| "Failed to get a response." | Click **Try again**. If the message appears again, name the dashboard and the period in the question. |
| "Failed to send the question. Try again." | Send the question again. |
| "Failed to load the response. Reload the page." | Reload the page. The conversation stays. |
| "AI Assistant is busy. Try again in a minute." | Wait a minute and send the question again. |
| "AI Assistant is still answering your last question." | Wait for the response to your last question, then send the next question. |
| "You asked N questions in the last 24 hours, the most that AI Assistant allows. Try again later." | N is your workspace's limit, which is 50 questions in 24 hours by default. Wait until the earliest of those questions is more than 24 hours old. |
| "AI Assistant can't accept this question." | Change the question and send it again. A question can be up to 2,000 characters long. |
| "Conversation not found. Start a new conversation." | Click <picture><source srcset="../.gitbook/assets/icons/dashboards-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-add.svg" alt="New conversation" data-size="line"></picture> to start a new conversation. |
| "Conversation not found. AI Assistant deletes a conversation 30 days after its last question." | Click **New conversation**. |
| "Failed to load this conversation." | Click **Try again**. If the message appears again, start a new conversation with <picture><source srcset="../.gitbook/assets/icons/dashboards-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-add.svg" alt="New conversation" data-size="line"></picture>. |
| "Failed to save your acknowledgment. Try again in a minute." | Navixy didn't save your click on **Continue**. Wait a minute and click **Continue** again. |
| "Failed to check whether you acknowledged the notice." | Click **Try again**. If the message appears again, contact Navixy support. |

When voice input doesn't fill in the question, the panel shows one of the following messages under the question box:

| Message | What to do |
| --- | --- |
| "The browser doesn't let this page use the microphone. Allow it in the site settings, then try again." | Allow the microphone for Dashboards in your browser's site settings, then click <picture><source srcset="../.gitbook/assets/icons/dashboards-mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/dashboards-mic.svg" alt="Speak a question" data-size="line"></picture> again. |
| "The microphone isn't available. Connect a microphone or close the app that uses it. Then try again." | Connect a microphone. If a microphone is connected, close the other app that uses it. |
| "No speech was detected. Speak closer to the microphone and try again." | Speak closer to the microphone, and check that the microphone isn't muted. |
| "A question can have up to 2000 characters. Shorten the question and speak again." | Delete part of the text in the question box, then speak again. |
| "You used voice input N times in the last 24 hours, the most that AI Assistant allows. Enter the question instead." | You can speak up to 100 phrases in a workspace in 24 hours. Type the question instead. |
| "Voice input is unavailable right now. Try again later or enter the question." | Try again later, or type the question. |
| "Voice input failed. Try again or enter the question." | Try again. If the message appears again, type the question. |

## See also

* [Live status](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/live-status): Learn what the panels of the Live status dashboard show.
* [Trips](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/trips): Learn how Navixy detects trips and what the Trips dashboard shows.
* [Fleet health](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/conditions): Learn what the panels of the Fleet health dashboard show.
* [AI Assistant in Reports](reports.md): Learn how to ask for a report in plain language.
* [Navixy AI Assistant](README.md): Learn what the assistant answers in each Navixy product.
