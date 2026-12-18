# Introduction

[RFC9945](https://www.rfc-editor.org/rfc/rfc9945.html) says that the IETF community will treat people with kindness and grace, but not endless patience. It sets up a policy for the moderation of disruptive participation across the IETF's various public contribution channels and discussion forums. It establishes guardrails for moderation and a moderator team. This team is required to develop a set of moderation procedures and facilitate their consistent implementation with chairs and administrators. This document defines those moderation procedures.

## Scope

These procedures apply to all public online IETF forums, as described in Section 3 of RFC9945:
mailing lists, chat groups, and other systems that the IETF or its working groups have chosen to
use, such as GitHub repositories, wikis, and issue trackers.

They do not apply to the forums of the IRTF, the IAB, the RSWG, the RSAB, or the Independent
Submission Stream, unless those bodies explicitly agree. Some of those forums are hosted on IETF
infrastructure, so the address of a list is not always a reliable guide. The moderator team
maintains the current list of forums in and out of scope in [scope.md](scope.md), and updates it as
other bodies opt in.

These procedures cover the conduct of individual participants and the remedies applied to them.
They do not restrict the controls administrators already have over a forum as a whole, such as
filtering messages by header, holding all messages to a forum for moderation, or closing a thread.
Those controls are not remedies and are not recorded as incidents. A control aimed at a particular
participant is a remedy, and follows these procedures.

Remedies under these procedures apply only to online forums. They do not affect registering for or
attending IETF meetings, which is out of scope for RFC9945
([Section 3.1](https://www.rfc-editor.org/rfc/rfc9945.html#name-actions-that-are-out-of-sco)).
Other processes, such as the Ombudsteam's, may restrict meeting participation.

## Terminology

A **forum** is any public online IETF participation channel: a mailing list, a chat group, or discussion in
a collaborative tool such as GitHub.

An **administrator** is someone assigned to manage a forum
([RFC9945 Section 1.1](https://www.rfc-editor.org/rfc/rfc9945.html#section-1.1)). Working group
chairs are by default the administrators of every forum their working group uses, and may delegate
that role ([RFC2418 Section 6.4](https://www.rfc-editor.org/rfc/rfc2418.html#section-6.4)). The
owners of non-WG lists are also administrators. The moderator team administers the plenary forums,
and any forum that has no other administrator or whose administrators are unresponsive. Where a
forum has more than one administrator, they are each other's **co-administrators**.

An **incident** is a single occasion on which an administrator finds that a participant's conduct in
a forum was disruptive. The participant whose conduct it was is the **respondent** of that incident.

A **remedy** is a hold for moderation or a ban applied to a respondent because of an incident (see
"Remedies").

The **action-taker** for an incident is the one person who acts on it: reporting it, applying any
remedy, and sending the private notice.

## Principles

Applying these procedures requires judgment both in deciding whether conduct is an incident and in
choosing a remedy. Decision-makers are expected to follow the principles in
[principles.md](principles.md), and reviewers consider them. A respondent who believes a principle
was not followed may raise that when asking for review, but it does not by itself overturn a
decision.

A missed step is done as soon as it is noticed. A missed or late step is not by itself a reason to
rescind an incident or reduce a remedy.

# Responsibilities

## Moderator team

The moderator team can be contacted at ietf-moderators@ietf.org. Participants may use this address
to report disruption, to ask for an incident to be rescinded or a remedy reduced, or to ask any
question about these procedures. Administrators use it to report incidents.

The moderator team's responsibilities are to:

* Define these procedures, with community input, for approval by the IESG
* Propose updates to these procedures based on experience, following the same community input and
  approval process
* Act as administrators of plenary forums
	- ietf@ietf.org
	- last-call@ietf.org
	- Plenary session Zulip chat
* Act as administrator of last resort
	- If there is no defined administrator
	- If administrators are unresponsive
* Handle disruption by one person across more than one forum, applying the remedy to the forums
  disrupted or across the whole IETF (see "Disruption across multiple forums")
* Provide training and guidance to administrators
* Maintain the incident register
* Maintain the list of forums in and out of scope, in [scope.md](scope.md)
* Review remedies longer than 28 days, and look for patterns in their use (see "Oversight")
* Handle existing posting rights actions when these procedures take effect (see "Existing posting
  rights actions")
* Report periodically to the IESG on remedies applied
  ([RFC9945 Section 4](https://www.rfc-editor.org/rfc/rfc9945.html#section-4))
* Publish an annual report on the use of these procedures (see "Who sees what")
* Respond to requests and perform actions in a timely manner (normally within 48 hours, and always
  within one week), unless the requests are themselves found to be disruptive or abusive (a
  respondent's first request to review an incident never is). This does not apply to reviewing held
  messages; see "Handling messages held for moderation"

## Administrators

* Accept, acknowledge, and keep track of reports of disruption in their forums
* Implement these procedures
* Report incidents, and the remedies applied, to the moderator team for the incident register
* Send the respondent a private notice for every incident, and send the moderator team a copy
* Send a public statement when one is required (see "Actions not gated by the incident count")
* Hand the case to the moderator team if the same person is disrupting other forums too (see
  "Disruption across multiple forums")
* Notify co-administrators of reports and actions taken
* Review held messages, on a best-effort basis
* Remove each remedy at the end of its period, and tell the moderator team
* Respond to a respondent's requests about their own incidents within one week, or, if unavailable,
  pass the request to the moderator team, which responds instead

Administrators may also rescind any incident in their forums, or reduce its remedy, including one
recorded by an administrator they have replaced, and tell the moderator team. Where the moderator
team took the action, the administrators consult the moderator team first (see "Rescinding an
incident" and "Reducing a remedy").

## Participants

Participants who see disruption occurring in a single forum should report it to that forum's
administrators. If it's across multiple, report to the moderator team. Replying on the forum should
be avoided as it usually adds to the disruption. Reporting early, before a thread escalates, is better
than waiting.

A working group's administrators can be reached at `<wg>-chairs@ietf.org`, and a mailing list's
owners at `<list>-owner@ietf.org`. A group's Datatracker page lists its chairs. For multiple lists,
or general queries, contact the moderator team at `ietf-moderators@ietf.org`.

Participants are responsible for every message sent in their name, including messages written or
sent by AI tools or agents acting for them.

## Respondents

A participant asked to stop disrupting a forum must do so immediately
([RFC9945 Section 4](https://www.rfc-editor.org/rfc/rfc9945.html#section-4)).

A respondent can:

* Expect a private notice for every incident, saying why the conduct fell short, what remedy was
  applied and why, and how to ask for review or appeal.
* See the history of incidents recorded against them, the maximum remedy available against them,
  and any remedy in force, by asking the moderator team (see "Who sees what").
* Ask for a public statement about an incident, ask for their remedy to be mentioned in it, and ask
  that no correction be sent if the incident is rescinded.
* Ask the action-taker to rescind an incident or reduce a remedy, and get a response. If not
  willing to accept it, or there is no response within one week, ask the forum's other
  administrators. Where the moderator team took the action, ask other members of the moderator
  team.
* Ask the moderator team to review an administrator's decision. The moderator team does not
  overturn the decision; it may ask the administrators to reconsider.
* If not willing to accept the administrators' response, or there is no response within one week,
  take the disagreement to the responsible Area Director, or to the IETF Chair if there is none.
* If not willing to accept the Area Director's or IETF Chair's response, appeal to the IESG, and if
  not willing to accept the IESG's response, appeal to the IAB
  ([RFC9945 Section 4.1](https://www.rfc-editor.org/rfc/rfc9945.html#section-4.1)).

The private notice names the responsible Area Director and gives their address. A working group's
Datatracker page also names its responsible Area Director. The IESG can be reached at iesg@ietf.org.

A first request to review each incident, and any appeal, is never treated as disruption or counted
against the respondent. Repeating a request that has already been answered, without new
information, may be disruption. Taking it to the next step above is not repetition.

## Oversight

The moderator team watches how these procedures are used, to catch misuse and uneven impact:

* It reviews every remedy longer than 28 days, after it is applied.
* It looks for patterns in the register: by action-taker, by forum, by the respondent's region where
  known, and by whether the respondent is new to the IETF. This includes looking for any
  administrator who applies remedies much more readily than others.

A respondent is counted as **new to the IETF** if their earliest recorded participation - their
Datatracker account, their first message to an IETF list, or their first meeting registration - was
less than two years before the incident.

If the moderator team thinks an administrator is going too far, it tells the administrator. The
moderator team does not manage administrators: if the administrator disagrees, the moderator team
raises the matter with the responsible Area Director, or with the IETF Chair where there is none.

# Administrator procedures

## Incidents

Incidents and respondents are defined under "Terminology".

### What counts as disruption

The forms of disruption below are examples. The list is not exhaustive: whether conduct is
disruptive is a matter for the administrator's judgment, guided by the [principles](principles.md).

- [Uncivil commentary](#handling-uncivil-commentary)
	- Attacking people
	- Attacking groups of people
	- Attacking an idea in an insulting or excessively hostile manner
	- Clearly lacking in respect and courtesy (the expectations of [RFC7154](https://datatracker.ietf.org/doc/html/rfc7154))
	- Inciting hate
- Public harassment, as defined in the
  [IETF anti-harassment policy](https://datatracker.ietf.org/doc/statement-iesg-ietf-anti-harassment-policy-20131103/).
  Handle it as an incident under these procedures, and also report it to the Ombudsteam (see
  [Handling disruption](#handling-disruption))
- [Messages unrelated to the forum's purpose](#handling-messages-unrelated-to-the-forums-purpose)
- [Behavior that hinders the work of the group](#handling-behavior-that-hinders-the-work-of-the-group)
- Sealioning (arguing ad nauseam): incessant requests for evidence or data, even while remaining superficially polite
  ([RFC9945 Appendix B](https://www.rfc-editor.org/rfc/rfc9945.html#appendix-B)). It is judged by
  its effect, not by guessing at intent: the requests continue after reasonable answers have been
  given, and degrade the progress of technical debate. See also the descriptions from
  [Merriam-Webster](https://www.merriam-webster.com/wordplay/sealioning-internet-trolling) and
  [Wikipedia](https://en.wikipedia.org/wiki/Sealioning)
- [Astroturfing](#handling-astroturfing) (an orchestrated campaign): a campaign to make a position appear to have wider
  support than is the case. See also the descriptions from
  [Merriam-Webster](https://www.merriam-webster.com/dictionary/astroturfing) and
  [Wikipedia](https://en.wikipedia.org/wiki/Astroturfing)
- [Messages containing confidential information](#handling-messages-containing-confidential-information)
- [Repeated inclusion of derivative rights notices](#handling-repeated-inclusion-of-derivative-rights-notices)
	- As per the [IESG statement](https://datatracker.ietf.org/doc/statement-iesg-statement-on-clarifying-derivative-works-rights/)
- [Messages containing slop](#handling-slop)
- [Debating specific moderation actions](#handling-debate-about-moderation-actions) outside
  mod-discuss@ietf.org

As [RFC9945 Appendix B](https://www.rfc-editor.org/rfc/rfc9945.html#appendix-B) says:

> These items are examples. Moderators and administrators may take moderation actions for many
> other cases.
>
> The moderator team's task consists of subjective judgment calls. Behaviors not listed here might
> require moderation, and it is not possible to write a complete list of all such behaviors.

The same is true of administrators acting under these procedures.

### Counting incidents

Incidents are counted as follows:

- A connected series of messages - one thread, or several messages over a short period making
  the same disruption - is **one** incident, not one per message. The series ends when the
  respondent is asked to stop or notified of an incident; conduct that continues after that is a
  new incident.
- Incidents are counted per participant across the whole IETF, not per forum. An incident recorded
  by the administrator of one forum counts when the administrator of another forum acts later.
- An **eligible incident** is one that has not been rescinded and whose date is within the past
  five years. Only eligible incidents are counted. Older incidents stay in the register; they just
  stop counting. RFC9945 does not set the five-year window: it is a starting point, and will be
  reviewed in the light of experience along with the rest of these procedures.
- The count includes every eligible incident, regardless of its form.

Every incident must be recorded in the incident register and notified to the respondent, to
co-administrators, and to the moderator team.

## Incident register

Incidents are recorded in the **incident register**, which the moderator team keeps privately. The
IESG may request data from it.

Administrators do not use the register directly: they report incidents to the moderator team, which
records them and tells the administrator the maximum remedy available (see "Handling disruption").
This is an interim arrangement: the moderator team anticipates self-service tooling for
administrators later, and will update these procedures when it is available.

### What the register records

For each incident:

- An identifier
- The date of the incident (when the conduct occurred), and the date it was recorded
- The forum(s) in which it occurred
- The form of disruption
- The respondent
- The action-taker
- The remedy applied, if any: whether hold or ban, its duration, and when it ends
- Whether it has been rescinded, by whom, when, and why
- Whether a remedy has been reduced, by whom, when, and why
- Links to the messages concerned, the private notice sent to the respondent, and any further
  correspondence with them

Although the register is not public, write everything in it as if it were. Record which content the
remedy was applied for, by linking to it rather than copying it, and which form of disruption it
is. Do not record personal assessments of the respondent, opinions about them, or speculation about
their motives.

One human always takes the action, and is recorded as the action-taker. Where administrators
decided jointly, one of them still takes the action and is the action-taker for that incident. They
may name the others in the register, but that grants no additional access.

### One record per person

Incidents are recorded against the respondent as a person, not against an email address or
account, so every address and account they use shares a single incident count. The record notes
the respondent's Datatracker account, if they have one, and every address and account that
disruption has come from.

A person does not avoid the incident count by using multiple addresses or accounts. If credible
evidence shows that disruption from another address or account came from the same person, the
moderator team records the incident in that person's existing record. If the identification turns
out to be wrong, the fix is to rescind the incident.

### Who sees what

For now, apart from the moderator team itself, the people below get this information by asking the
moderator team. The moderator team anticipates more automated tooling for this in future.

| Who | Sees |
|---|---|
| The action-taker, at the point of recording an incident | the maximum remedy available against the respondent based on the remedy ladder |
| The action-taker, the respondent, the moderator team, the IESG, and the IETF LLC's legal counsel | the full detail of that incident |
| Any respondent | the history of incidents recorded against them, the maximum remedy available against them, and any current remedy in force |
| The moderator team, the IESG, and the IETF LLC's legal counsel | every incident, and every participant's incident count and history |

Once a year the moderator team publishes a report on the use of these procedures in that year, on
ietf@ietf.org and mod-discuss@ietf.org, so that the community can hold the moderator team and
administrators to account. It gives:

- the number of incidents recorded, by form of disruption and by forum
- the number of remedies applied, by type and duration
- the number of individuals with each type and duration of remedy against them
- the number of incidents rescinded and remedies reduced
- how many respondents were new to the IETF

and whatever commentary the team wishes to add, including on any patterns found under
"Oversight". The report does not identify respondents or action-takers.

### Rescinding an incident

Rescinding an incident withdraws the finding: the incident is treated as never having been recorded.
Any of the following may rescind an incident, acting alone and giving a reason:

- The action-taker, for their own incidents
- Any current administrator of the forum
- The moderator team
- The IESG

Where the moderator team took the action, an administrator of the forum consults the moderator
team before rescinding the incident
([RFC9945 Section 3](https://www.rfc-editor.org/rfc/rfc9945.html#section-3)). An incident that
covers more than one forum is rescinded only by the moderator team or the IESG. Administrators of
other forums may not rescind an incident; they ask the moderator team or the IESG.

The respondent asks for an incident to be rescinded as described in "Respondents".

It is appropriate to rescind an incident when it is found that the determination of disruption was
made in error. If the incident did occur but the respondent is determined to be willing to improve
their behavior, then reducing the remedy (see below) is a better choice.

A finding may also be in error because the respondent's account was compromised and the messages
were not theirs. A hold may still be appropriate until the account is secured, and repeated
compromises are a reason to keep it.

A rescinded incident is no longer eligible: it is removed from the count and from the calculation of
remedies available against this respondent. It remains visible in full (marked rescinded) to the
action-taker, the respondent, the moderator team, the IESG, and the IETF LLC's legal counsel.

Whoever rescinds an incident [tells the respondent](templates.md#rescinding-an-incident),
the administrators of the forums concerned, and
the moderator team, which updates the register, giving the reason.

Whoever rescinds an incident also reviews any remedies currently in effect on the respondent, to
see if they should be reduced or removed.

If a public statement was made about the incident, whoever rescinds it [sends a correction](templates.md#rescinding-an-incident)
to the same forums, saying that the finding has been withdrawn, unless the respondent asks that none be sent.

When an incident is rescinded because the finding was made in error, whoever rescinds it should
apologize to the respondent, privately, and also publicly in the correction if a public statement
was made.

### Reducing a remedy

Reducing a remedy lifts it, or brings its end date forward. It changes the remedy, not the
finding: the incident stays in the register and stays eligible, and the remedy ladder is unaffected.

Any of the following may reduce a remedy, acting alone and giving a reason:

- The action-taker, for their own incidents
- Any current administrator of the forum
- The moderator team
- The IESG

As with rescinding, an administrator consults the moderator team before reducing a remedy that the
moderator team applied. Where the remedy covers more than one forum, the administrator may reduce
it in their own forum, and the moderator team decides for the others.
Administrators of other forums may not reduce a remedy.

The respondent asks for a remedy to be reduced as described in "Respondents", for example by
undertaking to change their behavior. Reduction is a grace and not a right.

Whoever reduces a remedy tells the respondent, the administrators of the affected forums, and the
moderator team, which updates the register, giving the reason. If the remedy is lifted immediately,
follow "Removal of a remedy" below now; if its end date is brought forward, follow it on or before
the new end date.

### Existing posting rights actions

RFC9945 obsoletes the posting rights (PR) actions of [RFC3683](https://www.rfc-editor.org/rfc/rfc3683.html).
When these procedures take effect, the moderator team handles each PR action listed on the
[IESG's PR actions page](https://www.ietf.org/about/groups/iesg/posting-rights-actions/) as follows:

- If the PR action was approved or last updated within the past five years, record three incidents
  against its respondent in the register, each dated on the date of that approval or update. A PR
  action always follows several incidents of disruption, so the respondent does not start from
  zero; their next incident is their fourth.
- If it was approved or last updated more than five years ago, record nothing, as any incidents
  it represented would no longer be eligible.

In either case, remove the restrictions the PR action imposed by setting the respondent's Moderation
setting back to "List default" on every affected list, and send them a private message saying so and linking to
these procedures.

## Remedies

### The remedy ladder

The number of eligible incidents, **including the one being handled**, sets the maximum remedy
available. The moderator team works this out from the incident register and tells the action-taker
the maximum. Any remedy up to and including that maximum may be applied - or none at all. In
general, the minimal action necessary should be taken.

| Eligible incidents (including this one) | Maximum remedy |
|---|---|
| 1 | 3 days |
| 2 | 7 days |
| 3 | 28 days (1 month) |
| 4 | 90 days (3 months) |
| 5 | 365 days (one year) |
| 6 or more | 1825 days (5 years) |

A remedy is a **hold for moderation** or a **ban**, of any duration up to the maximum. No remedy
may exceed five years. A respondent is immediately eligible for another five-year remedy if an
incident occurs within one year after the end of a previous five-year remedy, whatever their
incident count at that time.

A single incident, however serious, unlocks nothing beyond a 3-day remedy. Where conduct is serious
enough that the ladder is plainly an inadequate response, raise the matter with the IESG, or with the IETF LLC where it has
powers to act.
These procedures do not give administrators a route around the ladder.

### Choosing between a hold and a ban

A hold for moderation is the default: the respondent's messages are reviewed before delivery, so
non-disruptive messages still reach the forum.

A ban stops messages reaching the forum at all. Prefer a ban only where a hold will not work:

- the volume of held messages is unmanageable for the administrators, or
- the respondent is using the moderation queue itself disruptively

A hold already in force may be converted to a ban for the remainder of its duration. Whoever
converts it must [tell the respondent](templates.md#converting-a-hold-to-a-ban)
and the moderator team. Converting a hold does not extend it; a longer remedy requires a new incident.

### Actions not gated by the incident count

**Private notice to the respondent.** Mandatory for every incident. See "Handling disruption" below.

**Public statement.** Required when a remedy longer than 14 days is applied, or when the respondent
asks for one ([RFC9945 Section 4](https://www.rfc-editor.org/rfc/rfc9945.html#section-4)).
Otherwise at the administrator's judgment, for any incident. Send it to each forum to which the
remedy applies, or, if no remedy was applied, to the forums the original message was sent to. Copy
the moderator team so it has a record. For a remedy across every IETF forum, see "Disruption across
multiple forums".

- Advise why the message falls short of our standards
- Include a link to these procedures, and to [RFC7154](https://datatracker.ietf.org/doc/html/rfc7154)
  where relevant
- If a remedy has been applied:
	- If longer than 14 days, it must be mentioned
	- If the respondent requests, it must be mentioned
	- Otherwise, it may be mentioned
- If the incident is later rescinded, a correction follows (see "Rescinding an incident")

**Central address block** and **hiding a message from the mail archive** are not remedies on the
ladder. They are anti-spam and confidentiality measures, covered in the relevant subsections below.

## Handling disruption

If the disruption is across more than one forum, see the [next section](#disruption-across-multiple-forums).

If the disruption may also be [harassment](https://datatracker.ietf.org/doc/statement-iesg-ietf-anti-harassment-policy-20131103/),
report it to the Ombudsteam. Their work is strictly confidential and takes time. Do not assume they will take action, so in all cases
these procedures should still be followed. Any actions they take will be in addition to these procedures.

Follow these steps for every incident:

1. Discuss the message(s) with your co-administrators and decide whether the conduct was disruptive.

2. Decide whether to ask the participant to stop before recording an incident. For judgment-based
   forms of disruption, you should follow the "Warning first" principle in [principles.md](principles.md)
   unless they have already been asked to stop the same or similar conduct. If you
   [ask](templates.md#asking-someone-to-stop)
   and the conduct stops, there is no incident. If the conduct is egregious, you may apply a remedy of up
   to 3 days immediately, without asking first, and go on to step 3.

4. Report the incident to the moderator team, with whatever you have of the details listed under
   "What the register records". The moderator team records it in the register and tells you the maximum remedy available against the respondent.

5. Choose a remedy, up to that maximum, or none, following "Choosing a remedy" in
   [principles.md](principles.md#choosing-a-remedy). A remedy of up to 3 days is always available,
   so you may apply one without waiting for the moderator team's reply. Apply it only to the forum
   where the incident occurred. On a mailing list, apply a hold by setting the respondent's
   Moderation setting to "Hold for moderation", or a ban by setting it to "Reject (with
   notification)". Tell the moderator team what you applied and when it ends, and keep track of that
   date yourself: it is your job to remove the remedy when it expires.

6. Send a [private notice](templates.md#private-notice-to-the-respondent) to the respondent:
   - Advising why the conduct falls short of our standards
   - Noting that prior incidents were taken into account, if you chose the remedy after the moderator
     team's reply and it shows there were any
   - Including a link to these procedures
   - Advising the remedy applied, if any, and its duration
   - Saying briefly why that remedy and duration were chosen (see "Reasons" in
     [principles.md](principles.md#fairness-and-oversight))
   - Saying how to ask for the incident to be rescinded or the remedy reduced, and how to appeal,
     naming the responsible Area Director and giving their address, or the IETF Chair if there is
     none (see "Respondents")
   - If a hold is applied, saying that non-disruptive messages will be allowed through to the forum
     on a best-effort basis
   - Adding anything the relevant subsection below requires

7. Notify your co-administrators, and send the moderator team a copy of the private notice.

8. Send a [public statement](templates.md#public-statement)
   if the remedy is longer than 14 days or the respondent asks for one;
   otherwise consider whether to send one.

In examining threads for disruptions, administrators should judge disruptions on qualitative (quality of technical content) and
quantitative (number of times a message causes a problem) aspects. An administrator is uniquely qualified to judge whether the
technical content provides a substantive addition to the discussion, whether it agrees or disagrees with the
draft or issue the working group is discussing. Quantitative counts can be generated by hand or by IETF tools.

### Disruption across multiple forums

When a participant disrupts more than one forum, the moderator team handles it in place of each
forum's administrators ([RFC9945 Section 3](https://www.rfc-editor.org/rfc/rfc9945.html#section-3)).
An administrator who sees this reports it to the moderator team and takes no further action, except
that to stop disruption in progress they may apply a remedy of up to 3 days in their own forum, and
tell the moderator team.

The moderator team records one incident listing every forum involved, taking in any remedy an
administrator has already applied. It applies the remedy to the forums disrupted, or to every IETF
forum when the evidence suggests that is needed: a participant who moves from forum to forum should
not be able to disrupt each new one in turn. The remedy ladder still limits how long the remedy
lasts.

A member of the moderator team is the action-taker for that incident, and sends the private notice.
A remedy an administrator applied while waiting becomes part of the moderator team's incident, so
the administrator consults the moderator team before reducing it (see "Reducing a remedy").

The moderator team tells the administrators of the forums involved what it applied and when the
remedy ends. A public statement about a remedy that applies to every IETF forum is sent to
ietf@ietf.org and mod-discuss@ietf.org, not to each forum.

### Handling uncivil commentary

Include links to [RFC7154](https://datatracker.ietf.org/doc/html/rfc7154) in the private notice.

### Handling messages unrelated to the forum's purpose

Consider if the message(s) would fit the purpose of another IETF forum.

If so, [reply in this forum](templates.md#redirecting-an-off-topic-discussion)
only, saying where the discussion belongs and asking participants to start a new thread there,
linking to this one if useful. Do not copy the other forum, as replies would then go to both.

For messages outside the remit of the IETF, treat as spam.

### Handling debate about moderation actions

A debate about whether a specific moderation action was right can take over a forum. The place for
it is mod-discuss@ietf.org, the public list for discussing IETF moderation policies and practices,
including specific actions.

If a debate about a moderation action starts in another forum, handle it as a message unrelated to
the forum's purpose: [reply in this forum](templates.md#redirecting-a-debate-about-a-moderation-action)
only, asking participants to continue on mod-discuss@ietf.org. Continuing the debate in the forum
after that is disruption.

This does not apply to:

- A public statement about an incident, or a correction when one is rescinded
- A respondent asking for review or appealing through the routes in "Respondents"
- Discussion on mod-discuss@ietf.org itself

### Handling astroturfing

Astroturfing is a campaign to make a position appear to have wider support than is the case. There are three types for
the purposes of these procedures:

1. A participant pretends to be multiple people in order to simulate a larger faction. If an administrator comes across
credible evidence of this behavior, it is an incident.

2. A group of participants uses false associations to make it appear that a point of view comes from more than one
employer. For example, three employees of example.com pretend to be from abc.com, def.com, and ghi.com to suggest there
is broad industry support for a position. If the administrator finds evidence the stated affiliation is false and
deceitful, it is an incident.

3. A stated affiliation is true but omits important disclosures. For example, a professor uses their university
affiliation while also under contract to a corporation with a financial interest in the question. The administrator
should remind the participant of the interest. If the participant does not then disclose, the administrator should
directly announce it to the forum. If the administrator believes the lack of disclosure is a deliberate attempt to
deceive, it is an incident.

Many new participants arriving and stating the same view is not by itself astroturfing or an
incident, and weighing their views is part of judging consensus.

When many people post identical or broadly identical content that brings no new technical argument,
holding back the flood is not censorship: the argument has already been heard. Administrators may
use forum-wide controls (see "Scope"), such as temporarily holding the first message from each new
subscriber, and let through messages that add something new. These controls are not remedies and
are not recorded as incidents.

Nothing in this section should be construed as a requirement for administrators to launch extensive investigations
into the true identities and/or affiliations of participants.

### Handling spam

Spam is not handled as an incident. It is dealt with as below, unless the sender is believed to be
a genuine participant, in which case it is treated as disruption under "Handling disruption".
If a genuine participant's account appears to have been compromised, record the incident as usual;
see "Rescinding an incident" for how to withdraw it once that is established.

#### Spam definition

[Disruptive posting](https://chairs.ietf.org/mailing-lists/disruptive-posting) identifies two types:

- Messages unrelated to the IETF
- Advertising

It notes this is a non-exhaustive list. These procedures add:

- Messages with no indication that the sender is a real person, such as automated posts that no
  person takes responsibility for. A message a person wrote with the help of AI tools, or had
  translated, is not spam for that reason
- Messages with no indication that the sender has an understanding of how the IETF works

Mentioning an event or activity that is likely to interest participants is not by itself
disruptive, whether or not the IETF sponsors it. Use reasonable judgment: it becomes a problem
only when it gets in the way of the forum's work.

#### Spam procedure

If the message has been automatically held for moderation because the sender is not a subscriber to any IETF list:

- Decide if the sender is likely to be a genuine newcomer
  - If yes, reject with [newcomer-rejection-message.txt](newcomer-rejection-message.txt)
  - If no, discard

If the message has been held for another reason:

- Reject or discard as needed

Otherwise, the spam has already been delivered to subscribers.

- Consider whether it should remain in the mail archive
  - If appropriate, ask support@ietf.org to hide it
- If the sender address may have been spoofed:
  - Does the tools team need to tighten controls?
  - Does the sender need to tighten DMARC?
- If the sender is believed to be genuine:
  - Treat as disruption

#### Dealing with repeated spam

As per the advice in [Spam control](https://chairs.ietf.org/mailing-lists):

- Ask support@ietf.org to block the address centrally
- For immediate results, ban this sender from the affected list (optional)

### Handling behavior that hinders the work of the group

This is conduct that may be civil and on topic but obstructs progress: for example, repeatedly
arguing against an approved charter, reopening a consensus call without new information, continuing
to debate a point after the chairs have clearly closed that debate, or making the same point in reply
after reply so that other voices are drowned out.

Disagreement, however persistent, is not disruption. The test is whether the conduct adds to the
discussion, not whether the administrator agrees with it. Asking the chairs to revisit a decision
with new information, or appealing under [RFC2026](https://www.rfc-editor.org/rfc/rfc2026.html#section-6.5),
is never disruption.

In the private notice, additionally identify the specific conduct, and say that it is the conduct
being addressed, not their technical position.

### Handling messages containing confidential information

Report the message to support@ietf.org.

A participant who shares confidential information by mistake, and has not done so before, is
reminded privately rather than recorded as an incident. It is an incident if they knew the
information was confidential, or if it happens again; this is in addition to, not instead of,
reporting it.

### Handling repeated inclusion of derivative rights notices

Outside of an internet-draft, [IESG Statement on Clarifying Derivative Works Rights](https://datatracker.ietf.org/doc/statement-iesg-statement-on-clarifying-derivative-works-rights/)
says that notices that claim that derivative rights are being withheld for a Contribution are not conformant to IETF policies.
Repeated inclusion of such notices is a disruption.

In the private notice, additionally:
- Refer to the [IESG Statement on Clarifying Derivative Works Rights](https://datatracker.ietf.org/doc/statement-iesg-statement-on-clarifying-derivative-works-rights/)
- Advise why this notice is not conformant to IETF policies
- Say that messages without the notice will be allowed through to the forum on a best-effort basis

### Handling slop

"Slop" is voluminous content that is devoid of technical substance: hundreds of words that make a
simple point, or no point at all. Slop is often the product of AI, though administrators are not
expected to determine whether the content was written by a human. Slop can also be uncivil, spam, or
unrelated to the forum's purpose, in which case it can be handled in accordance with the procedures
above.

Judge the message, not how it was produced. A message is not disruptive just because its author used
AI tools to write, edit or translate it, or says that they did. Replying to someone by repeatedly
calling their messages AI-generated, rather than responding to what they say, can itself be
disruptive.

## Handling messages held for moderation

Assess held messages on a best-effort basis, as administrators are reasonably able to. There is no
committed response time.

Immediate delivery of a message is not an automatic right. This applies whether a message is held
under a remedy or by a forum-wide control, such as one used to stop a flood. However, administrators
must not use the delay to let a consensus call close before a point raised in a held message has
been heard. If a held message adds something new, deliver it before the call closes, or extend the
call.

- If it is spam, follow the [spam procedure](#spam-procedure)
- If it is non-disruptive, allow it through
- If it is disruptive, reject it, saying why

Rejecting a held message is not by itself a new incident. If the held messages amount to a fresh
occasion of disruption, handle it under "Handling disruption" above.

If the volume of held messages is unmanageable, the hold may be converted to a ban for its remaining
duration - see "Choosing between a hold and a ban".

If the respondent is only sending non-disruptive messages:

- You have the option to temporarily remove the hold for moderation
- If disruption recurs, the hold may be reinstated without notice for the remainder of the remedy period

## Removal of a remedy

On or before the end of the remedy period:

1. Remove the hold or ban (for a mailing list, by setting the respondent's Moderation setting back to "List default").
2. Send a [private message](templates.md#when-a-remedy-ends)
   to the respondent confirming the remedy is no longer in place, and referring to what these procedures, as currently
   approved, say will happen if there is a further incident.
4. Tell the moderator team that you have removed it, and when.

Removing a remedy does not remove the incident from the count. It continues to count for five
years from the date of the incident.

# Repositories and other tools

These procedures apply to GitHub repositories, wikis, issue trackers, shared notes and similar tools
that the IETF owns, such as a repository in an IETF GitHub organization. Disruption there is
an incident like any other, and the remedy ladder applies.

The administrators of such a tool are the people who control it. For a working group repository,
these are normally the working group chairs.

A tool owned by an individual, such as a repository in a draft author's, editor's or chair's own
account, is not an IETF forum, even when the IETF links to it. Its owners are not administrators
under these procedures and do not record incidents. They may restrict participation as they see
fit.

Most of these tools have no hold for moderation, so a remedy is usually applied as a ban: for
example, blocking the respondent from the repository's GitHub organization until the remedy ends.
Disruptive comments may also be hidden, and a disruptive discussion locked. Like hiding a message
from the mail archive, these are not remedies on the ladder.

The administrator reports the respondent's account name on the tool, and the moderator team
identifies the person, as for any other address (see "One record per person"). If the person cannot
be identified, the incident is recorded against the account on the tool, which has its own incident
count. If that account is later linked to a person, its incidents are moved to that person's record.

# Chat moderation during sessions

Moderation of chat during a meeting session has a different procedure, reflecting the synchronous
nature of the discussion. Other chat forums follow the procedures above. A chat message is
disruptive if it would be disruptive as a message to a mailing list, and vice versa.

When an administrator sees a disruptive chat message during a session, they delete it immediately
if it is spam or contains confidential information. Otherwise, they post a public message to the
participant saying that further disruption will be moderated.

If the same participant disrupts the chat again in the same session, the administrator deletes the
message and blocks the participant from the chat for the rest of the session.

These actions are independent of the remedy ladder. If the conduct warrants it, the administrator may
also record it as an incident under "Handling disruption".
