# What my project conversations say about my work

[简体中文](CHAT_SUMMARY.md) · English · [How to work with me](README.en.md)

This summary draws on requests and revisions from several Codex projects on my computer, including a recent discussion about an ERP task pool. It describes things I’ve tried and decisions I’ve made. Some examples reached verification. Others are requirements I discussed.

## Test business data with a concrete example

I distinguish between metrics that can look similar at first glance. For penalty deductions, for instance, the penalty count is the number of entries, while the penalty amount is the sum deducted. With two deductions of 30 and 70, I expect to see two entries and a total of 100. For a report like this, I want the calculation checked against the source records and carried through to the exported Excel file. Once the numbers are right, the report header should match the example I supplied.

I apply the same care to dashboard filters. After I choose a region, the store selector should offer only stores in that region. For a dashboard shared by internal and external users, I distinguish between editing reports, managing accounts, and managing accounts for one particular company. I also care about whether those tasks work well on a phone.

## Make each stage of an automated job visible

ERP scheduling is a good example. I first asked for the ERP to manage schedules. We then clarified that the ERP should put jobs into a shared pool when due, and Python programs on several computers should claim and run them. One computer can process several batches concurrently, but only one computer should claim any given batch. I suggested 50 stores per batch as an example. The right batch size depends on the job.

Over the course of the conversation, three views emerged, each answering a different question.

| What I want to know | Where I expect to find it |
| --- | --- |
| What will run next, and which schedules are enabled? | Schedules. ERP and Python schedules appear in one list, where I can enable or disable several at once. |
| Which batches need attention now? | The task pool. It shows only batches waiting to be claimed, in progress, or failed, along with the worker computer and current step. |
| What happened during a particular collection run? | Run history. Each run gets one row, with its batches and steps in the details. Successful batches stay here too. |

I wanted a small first acceptance check. Generate one run, let one computer claim a batch, and watch the steps change in the ERP. During the conversation, the task pool was verified in a signed-in local session, and automated tests covered successful batches leaving the pool. At the end of the discussion, a successful NAS deployment and a live collection run across multiple computers were still unconfirmed. Those are useful starting points for anyone picking up the work.

## Match the deliverable to the person who will use it

In one discussion about a two-person project, I was developing and maintaining new features while a colleague maintained existing ones. I asked for a practical guide explaining how the development and maintenance branches relate to the version deployed on the NAS. Each person needed to know where to push changes and which branch to pull for a release.

For colleagues who publish product listings, I asked for a presentation they could follow on the job. It needed to cover selecting a store, entering product information, preparing images, and publishing. It also needed to show where to correct numbers or images afterward and how to handle an error. Walking one product through the entire process makes that material easier to use than a tour of individual buttons.

## I also use AI for visual and interactive prototypes

I’ve explored turning a short drama script into a one-minute video sample, as well as making mini-games, Three Kingdoms character cards, and interactive web pages. When reviewing character art, I’ve asked for a level gaze when a figure’s chin was tilted too high, and for background colors that distinguish card tiers. For an interactive page, I’ll share a reference and then point out whether the response to an input feels delayed.

These examples suggest where to start when working with me. Check a report with two records, run one batch through a scheduler, walk one product through a training presentation, or show me one character or a short clip. Once I can see a concrete result, it’s easier for me to explain what should change next.

Compiled on December 1, 2026.
