---
description: >-
  Ask for a report in plain language in Reports with Ask AI and learn what AI Assistant
  answers, how long it keeps a conversation, and what its messages mean.
tags:
  - reference
  - beta
---

# AI Assistant in Reports

**Ask AI** opens AI Assistant, which builds a report from a request in plain language. Describe the report that you need, for example the trips of all your assets yesterday, and AI Assistant proposes the report type, the period, and the assets. One click opens and runs the report. AI Assistant is Navixy AI Assistant in [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports).

{% hint style="info" %}
**Access**

Anyone who can open Reports can use **Ask AI**. AI Assistant has no access settings of its own. It proposes only the report types that you can run, and it uses only the assets that your roles let you see. To learn who can open Reports, see [Access to Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports#access-to-reports).
{% endhint %}

<figure><img src="../.gitbook/assets/reports-ask-panel.png" alt="The Trips and stops report in Reports for 6 assets and yesterday, with the AI Assistant panel open next to it. The report shows the totals in six tiles and a table with one row for each asset. The Ask AI button is at the top of the report. The AI Assistant panel says to describe the report that you need in plain language and offers five example questions: Trips of all my assets yesterday, Visits to my geo objects yesterday, Sensor readings for last week, Driving violations for last week, and Which reports can I run. The question box is at the bottom of the panel."><figcaption><p>The AI Assistant panel next to Trips and stops, with its example questions</p></figcaption></figure>

Here's what you can do:

* Ask for a report and open it, in [Report proposals](#report-proposals).
* Speak a question instead of typing it, in [Voice input](#voice-input).
* Continue or start a conversation, in [Conversations](#conversations).
* Have AI Assistant remember a fact, or forget it, in [Memory](#memory).
* Check how many questions you can ask, in [Limits](#limits).
* Find what to do when AI Assistant shows a message, in [Messages in the AI Assistant panel](#messages-in-the-ai-assistant-panel).

To open AI Assistant, click **Ask AI** on any page in Reports. The **AI Assistant** panel opens next to the report. To close it, click **Ask AI** again or press Esc. To make the panel wider or narrower, drag the edge of the panel that is next to the report. The browser remembers the width.

The first time that you open the panel, it shows the notice **Ask AI and your data**. The notice says that Ask AI sends your questions and the account data that it needs to answer them. The notice links to the privacy policy. Click **Continue** to start asking. **Decline** closes the panel, and the notice shows again the next time that you open it. After you click **Continue**, the notice doesn't show again in Reports or Dashboards, in any workspace, until Navixy changes the notice.

## Report proposals

AI Assistant proposes a report: the report type, the period, and the assets. It works with the report types that you can run.

To ask for a report, follow these steps:

1. In the question box at the bottom of the **AI Assistant** panel, describe the report that you need, for example "Trips of all my assets yesterday". In a new conversation, you can also click one of the examples in the panel. The example appears in the box, where you can change it.
2. Press Enter to send the question. To start a new line instead, press Shift+Enter.
3. Wait while the panel shows **Preparing a response…**. The reply appears under your question. Above its text, the panel names who answered, for example **Report builder**.
4. If the reply proposes a report, check the report type, the period, and the assets in the proposal, then click **Open report**. If the proposal is for the report that the page shows, the button is **Apply**.

The report opens and runs for the proposal's period and assets. **Apply** changes the report on the page in the same way. On a narrow screen, the panel closes so that the report shows.

<figure><img src="../.gitbook/assets/reports-ask-proposal.png" alt="The AI Assistant panel with the question &quot;Sensor readings for BG-04 Truck yesterday&quot;. The reply, from Report builder, says that the report is set up. Under the reply, a proposal shows the report type Sensor readings, the day Dec 17, 2026, and the asset BG-04 Truck (FMB140), with the Open report button. The question box at the bottom of the panel has the language mark EN and the microphone."><figcaption><p>A proposal in the AI Assistant panel: the report type, the period, and the assets, with Open report</p></figcaption></figure>

AI Assistant starts from the report that the page shows. You can ask for a change to that report, such as "Add Truck 7" or "The same for last week". The proposal keeps everything that you don't name.

You can name assets by their names. AI Assistant finds an asset by its name only when your roles let you see 200 assets or fewer. With more assets, AI Assistant proposes the report for all assets, and you choose the assets in the report. Replies and proposals name your assets as the report does: by name, or by ID when an asset has no name.

You can name periods in everyday words. "Last week" and the other periods of the period menu cover the same days as in the menu. A proposal follows the rules of the report: at most 31 days and at most 200 assets chosen one by one. AI Assistant can also tell you which reports you can run.

AI Assistant can answer with figures from **Trips and stops** and **Sensor readings**, such as the distance that each asset drove. The figures are totals for the period: for all the assets, for each asset, or for each sensor. AI Assistant doesn't list single trips, stops, or sensor readings. To see them, open the report.

For **Driver behavior**, AI Assistant can describe the report and propose it, but answers no figures from it. Its proposal opens the report for all violation types.

For **Locations and visits**, AI Assistant can also describe the report and propose it, but answers no figures from it. Its proposal opens the report for all geo objects, with a **Minimum visit duration** of 2 minutes. On the **Locations and visits** page, **Apply** changes only the period and the assets, and keeps the geo objects and the minimum visit duration that the page shows.

AI Assistant can also give the latest coordinates of your assets, for example when you ask "Please show last latitude longitude of assets". The reports have no such data, so AI Assistant reads it from [Fleet details](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/live-status#fleet-details) in Dashboards, which has the last position that each asset sent. AI Assistant reads up to 50 assets from this table and counts the remaining assets. It doesn't give addresses or the names of geo objects.

In the same way, AI Assistant can use your dashboards for other figures that no report has, such as how many assets are online. It reads only the dashboards that your roles let you open. Without [access to Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards#access-to-dashboards), AI Assistant answers only from the reports.

## Voice input

You can speak your question instead of typing it. For voice input, you need a microphone, and your browser needs permission to use it.

To speak a question, click <picture><source srcset="../.gitbook/assets/icons/reports-mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-mic.svg" alt="Speak a question" data-size="line"></picture>, speak, and click <picture><source srcset="../.gitbook/assets/icons/reports-stop-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-stop.svg" alt="Stop recording" data-size="line"></picture>. A clock shows how long you have spoken. After 30 seconds, the recording stops by itself. To cancel the recording, press Esc. The panel shows **Recognizing…**, and the text appears in the question box, after anything that you typed. Check the text, change it if needed, and send the question.

You can speak in English, Russian, or Spanish. The language mark in the question box, for example **EN**, shows the language to speak. To change the language, click the mark and choose a language. The browser remembers your choice. Speech in another language becomes wrong text. If the text doesn't appear, see the voice input messages in [Messages in the AI Assistant panel](#messages-in-the-ai-assistant-panel).

## Conversations

AI Assistant keeps your conversation while you work in the same browser tab. You can move between reports, close the panel, or reload the page, and the conversation stays. A new browser tab, another browser, or another workspace starts a new conversation. A conversation belongs to you and to one workspace, and no one else can read it.

To start a new conversation, click <picture><source srcset="../.gitbook/assets/icons/reports-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-add.svg" alt="New conversation" data-size="line"></picture> at the top of the panel. AI Assistant keeps a conversation for 30 days after its last question.

## Memory

AI Assistant can remember facts that you tell it and uses them in later conversations. To make AI Assistant remember a fact, say so in your question, for example "Remember that Van 7 is our spare vehicle." AI Assistant keeps your 20 latest facts in a workspace, even after the conversation ends. A new fact replaces the oldest fact. Your facts belong to you and to one workspace, and no one else gets them.

When AI Assistant offers to forget a fact, the panel shows the fact under the reply, under **AI Assistant remembers**. To forget the fact, check it and click **Forget**. The fact then shows **Forgotten**. You can't undo **Forget**. Typing "yes" in the conversation doesn't forget the fact: only **Forget** does.

## Limits

By default, AI Assistant answers up to 50 of your questions in a workspace in 24 hours. A workspace can have a different limit, which applies to each person in it. Reports counts your questions separately from [AI Assistant in Dashboards](dashboards.md). The count includes every question that you sent in the last 24 hours. When you reach the limit, AI Assistant tells you to try again later.

AI Assistant answers one question at a time, and a question can be up to 2,000 characters long. One question can take up to 3 minutes. If AI Assistant doesn't reply in that time, the panel shows "Failed to get a response."

A phrase is one recording. You can record up to 100 phrases in a workspace in 24 hours.

## Messages in the AI Assistant panel

When AI Assistant can't reply, or can't show or save its notice, the **AI Assistant** panel shows one of the following messages:

| Message | What to do |
| --- | --- |
| "Failed to get a response." | Click **Try again**. If the message appears again, change the question, for example name the report type, the period, and the assets. |
| "AI Assistant is busy. Try again in a minute." | Wait a minute and send the question again. |
| "AI Assistant is still answering your last question." | Wait for the reply to your last question, then send the next question. |
| "You asked N questions in the last 24 hours, the most that AI Assistant allows. Try again later." | N is your workspace's limit, which is 50 questions in 24 hours by default. Wait until the earliest of those questions is more than 24 hours old. |
| "Failed to send the question. Try again." | Send the question again. If the message appears again, contact Navixy support. |
| "Failed to load the response. Reload the page." | Reload the page. Your conversation stays in the panel. |
| "AI Assistant can't accept this question." | Reload the page and send the question again. If the message appears again, contact Navixy support. |
| "Conversation not found. Start a new conversation." | Click <picture><source srcset="../.gitbook/assets/icons/reports-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-add.svg" alt="New conversation" data-size="line"></picture> to start a new conversation. |
| "Conversation not found. AI Assistant deletes a conversation 30 days after its last question." | Click **New conversation**. |
| "Failed to load this conversation." | Click **Try again**. If the message appears again, start a new conversation with <picture><source srcset="../.gitbook/assets/icons/reports-add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-add.svg" alt="New conversation" data-size="line"></picture>. |
| "Failed to save your acknowledgment. Try again in a minute." | Navixy didn't save your click on **Continue**. Wait a minute and click **Continue** again. |
| "Failed to check whether you acknowledged the notice." | Click **Try again**. If the message appears again, contact Navixy support. |

When a fact under a reply, under **AI Assistant remembers**, can't be shown or forgotten, it shows one of the following messages:

| Message | What to do |
| --- | --- |
| "Failed to load this memory item." | If the message shows **Try again**, click it. If the message appears again, contact Navixy support. |
| "Failed to forget this memory item. Try again." | Click **Forget** again. |
| "Failed to forget this memory item." | AI Assistant can't forget this fact for you. Contact Navixy support. |
| "AI Assistant no longer remembers this." | AI Assistant has already forgotten this fact: you clicked **Forget** on another copy of it, or 20 newer facts replaced it. You don't need to do anything. |

When voice input doesn't fill in the question, the panel shows one of the following messages under the question box:

| Message | What to do |
| --- | --- |
| "The browser doesn't let this page use the microphone. Allow it in the site settings, then try again." | Allow the microphone for Reports in your browser's site settings, then click <picture><source srcset="../.gitbook/assets/icons/reports-mic-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-mic.svg" alt="Speak a question" data-size="line"></picture> again. |
| "The microphone isn't available. Connect a microphone or close the app that uses it. Then try again." | Connect a microphone. If a microphone is connected, close the other app that uses it. |
| "No speech was detected. Speak closer to the microphone and try again." | Speak closer to the microphone, and check that the microphone isn't muted. |
| "A question can have up to 2000 characters. Shorten the question and speak again." | Delete part of the text in the question box, then speak again. |
| "You used voice input N times in the last 24 hours, the most that AI Assistant allows. Enter the question instead." | You can record up to 100 phrases in a workspace in 24 hours. Type the question instead. |
| "Voice input is unavailable right now. Try again later or enter the question." | Try again later, or type the question. |
| "Voice input failed. Try again or enter the question." | Record the question again, or type it. |

## See also

* [Manage reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/manage-reports): Run a report, choose its period, and download its tables.
* [AI Assistant in Dashboards](dashboards.md): Learn which questions the assistant answers about your dashboards.
* [Navixy AI Assistant](README.md): Learn what the assistant answers in each Navixy product.
