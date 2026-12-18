# Homie Warm Introductions

Who would be comfortable making the introduction you need? Give Claude a few relationship notes and a reason to meet. Homie helps you pick whom to ask, explain why the conversation could be useful, and write a short note they can forward with permission.

## Try it with fictional notes

> I want to meet Jo at Fieldstone to learn how their finance team handles returns. My colleague Noor ran a pilot with Jo last month and they still meet on Fridays. Pat was at Fieldstone for two years but has never mentioned Jo. Who should I ask? Draft a two-sentence request and a note Noor could forward.

Claude should suggest Noor, explain what makes that route credible and leave Jo free to decline. Pat’s former employer alone gives no reason to assume an introduction is possible.

## Five ways to use Homie

| Skill | What to give Claude | What you get |
| --- | --- | --- |
| `/homie:find-intro` | A target, a goal and relationship notes | The best supported route, an alternative if one exists and a question to resolve any gap |
| `/homie:account-map` | Notes from different people about one account | A map of who knows whom, who owns the decision and whose role still needs checking |
| `/homie:draft-intro` | The people involved, a useful reason to meet and optionally a sample of your writing | A private request and a separate note to forward |
| `/homie:meeting-prep` | A meeting objective, past notes and any promises you made | An opening, questions grounded in the notes and a concrete next step |
| `/homie:pipeline` | A short list of accounts, contacts and recent activity | A prioritized plan that catches duplicate asks and respects declined introductions |

Use the commands in Claude Code or describe the task in your own words in Claude. You can use initials or role labels in place of names.

## Install in Claude Code

From a local copy of this folder, start a session with `claude --plugin-dir .`. To install from the published Homie repository, run this command inside Claude Code.

```text
/plugin install homie --marketplace usehomie/claude-plugin
```

## Data and permissions

These five skills work only with the context you provide to Claude. No Homie account is required. The bundle includes no MCP server, hooks, executable code or external data connections. It cannot search a Homie workspace, fetch profiles, update a CRM or send messages.

Your notes may include personal information. Share only what you are authorized to use and leave out private contact details. The plugin has no storage of its own and sends nothing to Homie. Claude processes your conversation under your Claude plan and organization settings. Review names, relationships and permissions before sharing any draft.

[Homie](https://usehomie.com) · [Support](https://usehomie.com/contact)

## License

The plugin is available under the [MIT License](LICENSE). Homie Labs Oy retains its rights to the Homie name and logo.
