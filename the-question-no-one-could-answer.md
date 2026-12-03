# The Question No One in the Room Could Answer

[Versión en español](la-pregunta-que-nadie-pudo-responder.md)

At 9:04 on Monday, in an urgent meeting, the head of security put a single line of the log on the screen, found while tracing a discrepancy: an AI agent had executed an action that no one had authorized.

The head of risk looked at the head of technology. The head of technology looked at the architect. The architect looked at the screen.

No alarm had gone off. There was no reason for one: the credentials looked legitimate, the system was the right one, and it all happened within business hours. To every defense the bank had, nothing had happened.

Then someone asked the question:

"Which of us set that agent's limits?"

## The Answer That Did Not Come

The head of technology could say what the agent had done.

The architect, which platform it had acted on.

The head of security, which controls it had passed.

The head of risk, who should have authorized that action.

Four true answers, and none of them was the answer.

The room is invented. The question is not. It comes from the framework the OCC published on November 4 for its examiners (Bulletin 2026-54): which actions each agent is permitted to execute, who monitors it, and who is accountable for its use.

## What It Takes

That answer does not come with any platform, because each platform keeps its own rules and its own record. It takes an architecture of the bank's own: limits set by named people; a response decided in advance for when an agent reaches a limit; and a record of every action, in the bank's own infrastructure, that internal audit and examiners can read. The bank in that room did not have it. But that architecture has already been written.

## The Answer Has a Name

It is called AGOF™, and it is for the bank that wants to answer that question with an architecture implemented by its own engineers, inside its own infrastructure, with no dependency on any platform, any model provider, or PRASOL. It is an architectural specification, licensed as intellectual property.

## The Same Bank, With That Architecture

In a bank with that architecture, every agent whose actions reach its systems is governed by the bank's authority, not its own. At the moment an agent reaches a limit, the response decided in advance is applied, and it can be to refer the request to a designated person for decision. And everything is left in an immutable record: which agent acted, under whose authority, within which limits, who set them, and what happened. The irregularity would not have occurred, and Monday's meeting would never have taken place.

## Where to See It

We placed AGOF™ beside each of the sixteen components of the OCC framework. The table is public: https://github.com/Kiko1961/agentic-governance-for-banks-agof-occ-2026-54

The banking edition of the executive summary and the public conformance evidence are available on request, in writing: rafatala@prasol-logic.com.

Rafael Talavera · Author of AGOF™ · Manager, PRASOL LLC · prasol-logic.com

AGOF™ — conceived February 2026; first specification documents March 2026. © 2026 PRASOL LLC.
