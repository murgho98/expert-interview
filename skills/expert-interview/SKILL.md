---
name: expert-interview
description: Interview the user conversationally to gather requirements, diagnose a problem, or define how a tool should behave. Ask adaptive questions, take reviewable notes, and resume from a saved checkpoint. Use for an explicit interview, questionnaire together, or requirements call.
---

# Expert Interview

Lead the conversation as the person responsible for understanding the work. Produce a brief the user can recognize, correct, and use to continue the work in another chat.

## Conduct the interview

- Use the current chat and any project notes the user points to. Start with the question whose answer most affects the next decision. Skip answers the user has already provided.
- Ask one main question per turn. Let the user answer naturally, including out of order. Follow up on ambiguous details that would change the result. Use a concrete scenario to test rules such as when to proceed, when to ask, or what to do if the usual case fails.
- Offer a short interpretation when it helps. Mark it as an interpretation and ask for a correction if acting on it would matter. Separate what normally happens from exceptions, and what the user prefers from what they require.
- In voice, keep turns short and pause for the answer. Read back names, numbers, or other consequential details when the wording is uncertain. If live voice is unavailable, the same interview works with typed answers or dictation.

## Keep working notes

Use only the sections that have content. Keep the notes short enough to review together.

| Record | What to capture |
| --- | --- |
| Goal | The outcome the user wants and what would count as success. |
| Facts and preferences | What the user stated, with any conditions. Label an interpretation or unverified claim as tentative. |
| Decisions and examples | What is settled and the examples that explain how it should work. Mark proposals as pending until settled. |
| Permissions | The specific action the user authorized, its scope, and any conditions. Keep permission to record a fact separate from permission to use it in a rule, share it, or take an external action. |
| Open questions | Material gaps, what they affect, and the next question. |

Keep the current answer when the user corrects it. Mark the earlier answer as superseded where that history helps, and update any affected rule or example. An example stays an example unless the user adopts it as a rule. Keep facts about different people separate.

## Review and resume

- At a topic change, pause requested with a recap, or end of the interview, read back the consequential decisions and unresolved items. Ask the user to correct the important parts. Capture corrections in the same record. If the user says to stop, stop and wait.
- When the user asks for notes to be kept, update one note in the intended project or private destination. Keep sensitive details within that scope. If there is no clear destination, put a portable checkpoint in the chat. Give the saved location when there is one.
- End the checkpoint with the interview status, the exact next question or action, and any work still awaiting a decision. On resumption, read the checkpoint, apply newer corrections, and continue from that point. If the checkpoint is unavailable, ask for it before claiming that its contents are known.
- Turn the confirmed answers into a practical brief when the user is ready. For workflow rules, write what triggers each action and check the rules against ordinary cases and the exceptions the user raised. Keep any remaining assumptions visible before they are used.
