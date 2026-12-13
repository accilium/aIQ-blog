---
layout: post
title: "The MCP Server Is the Website of the B2A Economy"
date: 2026-12-13
author: Maximilian
---

Twenty years ago, if you were selling websites to companies, the pitch was fairly straightforward. Whether you were selling to consumers or to other businesses, you’d have a very similar conversation. Okay, how do your customers find you? And once they’ve found you, can they actually do anything on your website? Get a quote, for example, or book an appointment?

Now say I ask my AI assistant to get me that quote. How does it go about it? Olivia and Justine Moore at Andreessen Horowitz write about how agents are starting to influence what we buy and who we buy it from. They call it the B2A economy. Business to agent. [Welcome to the B2A Economy](https://a16z.com/welcome-to-the-b2a-economy/)

I keep coming back to the website analogy because I think an MCP server can do something very similar for an agent. MCP stands for Model Context Protocol. It gives the assistant a standard way to find out what it can do with your systems and then, say, request that quote.

Which sounds like a fairly grand way of explaining why I’m building an MCP server at accilium. I actually just wanted to update our CI skill. CI as in corporate identity. It’s a set of instructions and reference files we give the assistant so whatever it produces looks like it came from us.

We talk a lot about wanting to be vendor-agnostic. And when I code in my spare time, I find it surprisingly easy to switch between Claude Code and Codex. The code is there, the tools are there, and I’ve already done the work of getting the whole thing to run. You need a good model, obviously. But if I’ve set up the project properly, I can open it in either one and get on with what I was doing.

So I was thinking, okay, how much of that applies to the way we work at accilium? How much of what I need to do my job is already digital, and how much of it can I actually connect an assistant to?

Anyway, back to the CI skill. The way I was trying to roll it out in Copilot Cowork, I ran into a limit of twenty supporting files. In Claude I’d have to publish the skill to our organisation. And then it occurred to me that every time I changed so much as one of those files, I’d be distributing the same skill in two or three different places. [Microsoft’s Copilot Cowork plugin documentation](https://learn.microsoft.com/en-us/copilot/cowork/cowork-plugin-development#companion-file-limits)

I’d just been reading about Skills over MCP when, the very next day, Anthropic announced the public beta for Claude and Claude Code. On MCP’s second birthday, of all days. The timing was funny because here I was trying to figure out how to distribute a skill, and now I could put it on the same server as our tools. [Anthropic’s Skills over MCP announcement](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)

So that’s what I’m building at accilium. We maintain the skill in one place. Say I change a reference file today. I’d like the person who uses the skill tomorrow to get the new version, whichever assistant they happen to be using. We can start with Claude, and as other assistants add support for Skills over MCP, they can pick it up from there too.

And once that connection exists, I can use it for actual tools as well. We have a new internal staffing tool, for example. I’d like to be able to ask my assistant to put in a holiday request. And then, if we’re allowed to dream a little, why stop there? I’d like to do my timesheet and submit my expenses the same way, without clicking through a different interface for each one.

Actually, I’d still quite like to see my expenses before I submit them. In an assistant that supports MCP Apps, I could have the form pop up right there in the conversation, check the amounts and correct anything the assistant got wrong. [MCP Apps announcement](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)

And you know those feedback forms you get on websites? Cloudflare basically put one on their MCP server. A coding agent can tell them what it tried to do, what it expected and where it got stuck. I wonder how often I’d bother filling out that form myself. [Cloudflare’s announcement](https://developers.cloudflare.com/changelog/post/2026-11-23-agent-feedback/)

I’m still thinking about which tools we’d want to make available to people outside accilium. The other way round, though, I know exactly what I would have liked as a consultant.

On a recent project with a new client, it took me about four weeks to get access to a virtual machine and the right Power BI dataflows and workspaces. I had to figure out what access I actually needed in the first place. And once I knew that, I still had to figure out who could give it to me.

Imagine I could have told my assistant on day one what I was going to work on. If the client offered an MCP server for onboarding consultants, my assistant could have gone through the client’s project documentation in Confluence, worked out which permissions I needed and helped me put in the right requests. Which, now that I think about it, brings me back to my coding setup. If the only way to find out who can give me access is to know somebody who knows somebody, my assistant has exactly the same problem I had.
