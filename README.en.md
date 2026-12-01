# How to work with me

[简体中文](README.md) · English

For examples of decisions I’ve made about reporting, automation, training, and visual prototypes, see [the summary of my project conversations](CHAT_SUMMARY.en.md).

I usually discuss requirements in Chinese. I also share screenshots, terminal output, and error messages in their original language. I often start with a concrete example, then refine the details once I can see the result. These notes reflect preferences I’ve expressed while working with AI. For any particular task, follow what I ask for at the time.

## What I’m working on

I’m connecting an existing ERP system with local Python data collection programs so that several computers can share the work. I care about whether the jobs run reliably and whether someone opening the ERP can see what still needs attention, which computer is doing the work, how far it has got, and where to look if it fails. My setup includes Windows, PowerShell, a NAS, and GitHub.

## How I like to develop an idea

- **When we’re discussing a proposal**, help me fill in the gaps. Walk me through one example, from the data going in to the result I’d see on screen. If I ask to see a mockup first or say to wait for my approval, give me something I can review and wait for my go-ahead.
- **When implementation starts**, get one small workflow running end to end. For example, generate one scheduled run, have one computer claim one batch, and show its progress in the ERP. Once that works, expand to several computers running in parallel.
- **Work with the project I already have.** Connect the relevant frontend, backend, and Python pieces. Use your judgment for routine implementation details. If two interpretations would produce different business outcomes, show me the difference with an example and ask which I want.
- **Give related work one clear place in the interface.** I want an overview of progress and a way to drill into details. For example, ERP and Python schedules belong in one list. A collection run gets one row in the history, with its batches and steps underneath.

## An example of how I make trade-offs

For a collection job covering every store, I once suggested 50 stores per batch. That was an example. The batch size can vary by job. What matters to me is that several computers can work at once, only one computer claims each batch, and progress feeds back into the ERP.

When I open the task pool, I want to see only **batches waiting to be claimed, batches in progress, and failed batches**. A batch leaves the pool when it succeeds. Its history stays available, including which computer ran it and what happened at each step. That lets me use the pool to see what needs attention today and the run history to investigate later.

## Troubleshooting and delivery

When I paste an error, start with the command I just ran and the environment it ran in. Give me a practical next step I can execute. If a page says an API endpoint is missing, first check whether I’m looking at the local ERP or the NAS deployment, then check which API and version that page actually reaches.

When you hand work over, please tell me in Chinese **where the change is live, how you verified it, and what I still need to do**. If several machines are involved, separate NAS shell commands from Windows PowerShell commands. Include the working directory and the expected output so I know whether each step succeeded. For a GitHub release, include a link to the branch or commit so I can check it.

Last updated on December 1, 2026.
