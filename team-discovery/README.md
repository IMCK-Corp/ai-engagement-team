# Team Discovery

A Claude skill for deciding what to build with AI inside a company.

An AI enablement lead talks with one team member about their week. The skill turns that conversation into a short, ranked plan: the real problems behind the request, a number on each, the simplest fix, and who should build it.

## What it does

1. **Before the call:** prepares six to eight questions, if the call hasn't happened yet.
2. **Findings:** lists every problem in the person's own words, with a number labelled as stated, estimated or calculated.
3. **Score:** rates each problem 1 to 5 on size, frequency, AI fit, data access and risk, and recommends the top three.
4. **Confirm:** the lead confirms the order before anything is written up.
5. **Brief:** a one-page Team Discovery Brief with the simplest fix for each problem (a habit or shared prompt, a Project, a skill, an automation or an agent), who builds it, and how to tell it worked.

## Built-in rules

- Regulated, client-facing or compliance work is parked unless the compliance team owns the fix.
- Personal AI accounts used with company or client information are always recorded as a concern.
- The brief never promises a tool or a date.

## Example

The `examples` folder has a fictional 30-minute call with an operations manager who asked for "a chatbot that knows everything about the company," and the brief the skill produced from it.

## How to use it

Upload `SKILL.md` as a skill in Claude, then paste a call transcript or notes and say who the person is.

Live case page: https://imck.ca/portfolio/team-discovery/
