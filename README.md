# AI Lawyer

[AI Lawyer](https://ailawyer.pro) connects Claude to the user's authorized AI Lawyer workspace for legal research, document review, agreement drafting, and case management. The plugin includes five skills and one remote MCP server. Answers and drafts are AI-generated legal information and working drafts, not advice from a licensed lawyer. Qualified legal review is recommended before relying on, signing, or filing any output.

## Account requirements

An AI Lawyer account with an active Pro plan is required for legal and workspace operations. Account status and billing management information are available without an active plan. The connection uses OAuth and is approved by the account holder.

## Capabilities

The server can read, create, update, and permanently delete records in the authorized workspace.

- Read account and subscription status, workspaces, cases, conversations, documents, and agreements.
- Search stored documents and read their extracted text.
- Create cases and conversations, rename and pin conversations, move conversations between cases, and replace case standing instructions.
- Store document text supplied by the user, retry document processing, and associate or disassociate documents with cases. Disassociation does not delete the document.
- Draft agreements, save revised versions, and export agreements as PDF or Word. Exports are returned through a link valid for 15 minutes.
- Permanently delete a case and the conversations inside it.
- Permanently delete a conversation, including its associated drafted agreement, if any.
- Permanently delete a stored document and its extracted content.

The skills require explicit user confirmation before each deletion and explain what will be removed. Case organization does not change the underlying document text. In team workspaces, access is limited to resources available to the connected account.

## Skills

| Skill | Purpose |
| --- | --- |
| Getting started | Account status, workspace overview, and first legal task |
| Legal research | Legal questions, relevant sources, and limitations |
| Contract review | Document analysis, obligations, deadlines, risks, and questions for a lawyer |
| Document drafting | Agreement preparation, revisions, version history, and PDF or Word export |
| Case organization | Grouping conversations and documents by matter, and case management |

## Example requests

- Ask AI Lawyer to explain the key legal considerations when terminating a commercial lease in California.
- Summarize the termination clauses and notice periods in my stored office lease agreement.
- Draft a mutual nondisclosure agreement and ask me for the required details before preparing the draft.

## Data handling

User requests, answers to drafting questions, selected document identifiers, and document text supplied by the user are sent to AI Lawyer for processing. Questions asked through the connector are saved as conversations in AI Lawyer. The plugin contains no executable code and stores no credentials. Access to shared team storage follows the connected account's authorization. The account holder can revoke the connection within AI Lawyer.

## Troubleshooting

An inactive subscription limits the available operations. Document search requires completed document processing. Connection issues and other product or security concerns can be addressed through the support channel below.

## Resources

- [Product documentation](https://ailawyer.pro/docs/use-ai-lawyer-in-claude-and-chatgpt)
- [Privacy Policy](https://ailawyer.pro/privacy-policy)
- [Contact and support](https://ailawyer.pro/contact)
- [Report an issue](https://github.com/AiLawTech/claude-plugin/issues)

## License

MIT.
