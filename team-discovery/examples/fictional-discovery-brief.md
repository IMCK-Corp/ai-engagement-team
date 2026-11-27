*Fictional example. Not a real company, person or conversation.*

# Team Discovery Brief: Jordan Reyes, Operations

- **Team member:** Jordan Reyes, Operations Manager
- **Team:** Operations (the call notes problem sits with the deal team)
- **Systems they use:** CRM, leadership slide deck, shared folders for policies, personal ChatGPT accounts (some deal team members)
- **Cost of time:** operations staff about $85 an hour, deal team about $120 an hour (both stated). Jordan's own rate not given.

## What they asked for

"What I'd really love is a chatbot that knows everything about the company."

## What is actually going on

The chatbot request is about new hires asking the same ten questions and nobody being sure which of three policy copies is current. Behind the rest of the call are two repeated tasks: a 3-hour copy and paste job every Friday that has put wrong numbers in front of the CEO, and call notes that only get written about half the time. The deal team has started fixing the notes problem on their own with personal ChatGPT accounts.

## Priority plan

### 1. Call notes into the CRM

- **In their words:** "Half the time they don't, because it takes about fifteen minutes and they're already on the next call."
- **Size:** about 20 calls a week at 15 minutes per note (stated); 5 hours a week, about 22 hours a month if every note were written (calculated); about $2,600 a month of deal team time at $120 an hour (calculated); about half of notes are never written (stated)
- **Simplest fix:** a shared prompt, later a skill, in a company-approved AI account. The person types rough bullet points right after the call, and it returns notes in the CRM's format for them to check and paste. Typed notes only. No call recording unless compliance agrees.
- **Who builds it:** a deal team member, coached by the lead
- **How we'll know it worked:** share of calls with notes in the CRM within one day (now about 50%); minutes per note (now about 15)
- **Score:** size 5 / frequency 5 / AI fit 5 / data 3 / risk 3 = 21

### 2. New hire questions and policy versions

- **In their words:** "Answering the same ten questions. And hunting for the latest version of a policy, because there are three copies in different folders."
- **Size:** 4 to 5 new hires a month, 1 hour a week each for their first month (stated); 4 to 5 hours a week of Jordan's time, about 17 to 22 hours a month (calculated); about $1,450 to $1,850 a month if Jordan's time is $85 an hour (estimate)
- **Simplest fix:** first, with no build, choose one official copy of each policy and archive the others. Then a Project loaded with only the official policies and the ten common questions. Answers name the policy they come from.
- **Who builds it:** an operations team member, coached by the lead. Jordan signs off on which policy copies are official.
- **How we'll know it worked:** Jordan's hours a week answering new hire questions (now 4 to 5); questions the Project couldn't answer, collected each week
- **Score:** size 4 / frequency 4 / AI fit 5 / data 3 / risk 4 = 20

### 3. Friday pipeline update

- **In their words:** "They export deals from the CRM, copy the numbers into the slide deck, and write a few lines on what changed."
- **Size:** 3 hours every Friday (stated); about 13 hours a month, about $1,100 a month at $85 an hour (calculated); 2 wrong numbers last quarter, caused by a deal counted in two stages (stated)
- **Simplest fix:** an automation. Fixed rules do the counting: pull the CRM export, flag any deal in more than one stage, and total each stage. Claude only drafts the "what changed" lines. A person checks the numbers before Monday.
- **Who builds it:** the lead, because it connects the CRM to the deck
- **How we'll know it worked:** hours on Friday (now 3); wrong numbers per quarter (now 2)
- **Score:** size 3 / frequency 4 / AI fit 3 / data 4 / risk 3 = 17

## Quick win this week

Jordan writes down the ten questions new hires ask most and links each one to the single correct policy. No tool needed.

## Not now

- **Compliance review queue (3 to 4 days, stated):** owned by the compliance team, and it covers investor and marketing material, so it is high risk. Suggest a separate conversation with compliance.
- **"A chatbot that knows everything about the company":** too broad to build or test. Narrowed to policies and new hire questions.

## Concerns

- **Personal AI accounts:** some deal team members paste client call notes into personal ChatGPT accounts. This is a policy gap. It needs a clear rule and a company-approved alternative.
- **Client information:** the call notes fix should only run in a company-approved account. Recording client calls would need compliance sign-off.
- **Leadership numbers:** a person must still check the pipeline numbers each week, even after automation.
- **Out-of-date answers:** someone must own keeping the official policies current.

## Questions to follow up

- Does the company have an approved AI account? If not, who decides?
- Which CRM is it, and can it export deals automatically?
- What fields should a CRM call note include? Can we get 5 to 10 example notes, with client details removed?
- What are the ten questions new hires ask, and who owns each policy?
- Do other managers answer the same new hire questions? If so, this problem moves up.
