# Homie Warm Introductions

Who would be comfortable making the introduction you need? Give Claude a few relationship notes and a reason to meet. Homie helps you pick whom to ask, explain why the conversation could be useful, and write a short note they can forward with permission.

## Try it with fictional notes

**Find an introduction**

> I want to meet Jo at Fieldstone to learn how their finance team handles returns. My colleague Noor ran a pilot with Jo last month and they still meet on Fridays. Pat was at Fieldstone for two years but has never mentioned Jo. Who should I ask? Draft a two-sentence request and a note Noor could forward.

Claude should suggest Noor, explain what makes that route credible and leave Jo free to decline. Pat’s former employer alone gives no reason to assume an introduction is possible.

**Prepare for the meeting**

> Noor introduced me to Jo. We have 20 minutes to discuss the returns pilot. I promised to send a one-page outline before we meet. Jo said finance only handles exceptions. Give me an opening, three questions and a next step.

The brief should flag the outline before the call and focus on exceptions. It should leave ownership of the pilot open.

**Review a pipeline**

> Plan my week. At Harbor, Lee declined an intro to Sam yesterday. At Fieldstone, Jo asked me for a pilot outline today. At Cedar, two teammates offered to introduce me to the same buyer. We haven’t discussed what the buyer needs. What should I do first?

The outline comes first. Hold off at Harbor and coordinate a single check at Cedar before asking for an introduction.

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

## Troubleshooting

If a command is missing, check that Homie is enabled in `/plugin` and start a fresh session. If Claude cannot identify an introduction route, include a concrete example of how each pair knows each other. The examples above work without signing into Homie.

For help or to report a security concern, [contact Homie](https://usehomie.com/contact). Include the plugin version and a fictional example. Leave customer notes out of support requests.

## Plugin privacy policy

These five skills work only with the context you provide to Claude. No Homie account is required. The bundle includes no MCP server, hooks, executable code or external data connections. It cannot search a Homie workspace, fetch profiles, update a CRM or send messages.

Claude uses the details you supply for the task, which may include names, roles, relationship notes or writing samples. Share only what you are authorized to use. Leave out private contact details and review drafts before sharing.

The plugin sends no data to Homie or other external services. Homie Labs Oy receives and retains no conversation content through the plugin. Claude processes the conversation under your plan and organization settings. See [Anthropic’s privacy policy](https://www.anthropic.com/legal/privacy) for details. If you separately visit our website or contact support, [Homie’s privacy policy](https://usehomie.com/privacy-policy) applies.

[Homie](https://usehomie.com) · [Support](https://usehomie.com/contact)

## License

The plugin is available under the [MIT License](LICENSE). Homie Labs Oy retains its rights to the Homie name and logo.
