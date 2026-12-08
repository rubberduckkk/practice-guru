# practice-guru

Short interview practice sessions built from your own Notion notes. You can run a session today in a chat with access to your Notion workspace. The standalone player is at the [design stage](DESIGN.md).

## Run your first session

In this project, open a chat with the Notion connection enabled and send:

> Run a Practice Guru session using the rules in README.md. Use Interview Questions → Database in my connected Notion. Start with 索引 → 索引的优缺点. Show me the passage, then wait for me.

The host retrieves the page directly. You can name a different page or section. If access fails, check that the connection can read the page, then retry the same prompt.

1. **Read.** The host shows one short passage in its original language, including relevant SQL, table, or diagram. If a diagram cannot be displayed, the host links to the source. Say **Ready** when you want the first question.
2. **Practice.** The host asks one bounded question at a time and waits for your answer before revealing feedback. Answer directly, ask for a **cue**, or say **show answer**. Feedback gives the answer and the deciding detail. If a question requires a diagram you cannot see, the host chooses a text-based question.
3. **Review.** The second question uses a fresh example of a previously practiced concept when due. On the first session, the host can use a second distinct idea from the passage. A one-idea passage can end after one question. Aim for five minutes including reading. End after two questions by default, with a maximum of three in a standard session.
4. **Finish.** The host leaves a checkpoint in the conversation with the source page, section completed, result per concept (unaided, cued, or missed), next passage, and a suggested review date. A missed answer goes into review. Further exploration starts only if you ask.

## Resume or capture an insight

- **“Resume Practice Guru.”** Reopen the same thread and send this to continue from its checkpoint. The host rereads the relevant Notion passage and uses the recorded results to choose a review. A new chat without that checkpoint can start from a named section. Durable cross-chat progress is a planned player feature.
- **“Go deeper on that answer.”** Get one worked example or follow-up outside the completed session.
- **“Save this example next to the passage in Notion: …”** The host locates the passage and adds your text there if the connection supports that write. It confirms the destination after success. If placement or writing is unavailable, it reports the limitation.
- **“Check this claim against the current documentation.”** The host identifies the product and version, shows a reference and a proposed revision, and waits for you to accept before updating the source.
