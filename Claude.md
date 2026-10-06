## Prompt

Good prompt should have the following parts:
+ set stage - your role, objectives, context
+ define task - what action has to be done, e.g. write, analyze, build
+ specify rule - style, tone, examples

Best approach is natural, conversational, and concise speaking.

If first response isn't what you are looking for:
+ ask follow up question - clarification, more detail, different angle
+ provide feedback - tell what you liked and didn't like
+ redirect or restart - start new chat or steer back

Iterative approach - first prompt rarely produces a perfect result:
+ treat first drafts as starting points
+ give specific feedback, more explicit the better
+ know when it is better to start fresh with clearer prompt vs trying to
  redirect

## Models

+ Opus - most complex tasks, multi-step financial analysis
+ Sonnet - every-day use

_Extended thinking_ is best to be enabled for project planning, trend analysis,
math and coding or technical problems.

_Research_ enables systematic, multi-angle investigations. In this mode complex
are automatically broken down, various sources are explored to deliver
comprehensive, cited report (5 to 45 minutes).

## 4D Framework for AI Fluency

__Delegation__. Deciding what work should be done by AI, and what by humans, and
how to distribute it.

__Description__. Clearly define outputs, guiding AI processes, specify desired AI
behavior.

__Discernment__. Thoughtfully and critically evaluate AI outputs, processes,
behaviors and interactions - assess quality, accuracy, determine areas of
improvement.

Simple evaluation of Claude's work:
1. Identify specific task to delegate. Collect 5-10 examples of regular tasks
  such as emails, reports, analysis.
2. Work with AI to reproduce the result systematically evaluating results.
  Include natural context that a human would have
3. Compare outputs with manually completed results.
4. Refine approach - adjust prompts, add more tailored examples, identify where
  human review is essential.

__Diligence__. Ethical and responsible use of AI.

https://anthropic.skilljar.com/ai-fluency-framework-foundations

## Personalization

_Memory_ is automatically stored and captures role, preferences, past decisions
and working style. Can be edited in Settings.

_Style_ defines how Claude responds. Presents are _concise_, _formal_,
_explanatory_. A custom one can also be created. Applies to all conversations.

## Project

[What are projects](https://support.claude.com/en/articles/9517075-what-are-projects)

A self-contained workspace with its own memory, chat history, knowledge base,
and instructions. Project can be shared with view only, edit, or owner mode, and
scale automatically when knowledge base reaches context limits - Claude simply
pulls in only necessary information through [Retrieval Augmented Generation](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
(RAG).

Use cases:
+ Materials that will always be referenced: meeting notes, survey results,
  reports
+ Consistent requirements for Claude: tone, response template
+ Collaboration project

Best practices:
+ Start focused, then expand
+ Keep knowledge base current
+ Write clear instructions
+ Name documents descriptively and reference them by name

## Artifacts

Standalone, interactive outputs created by Claude in a dedicated window
alongside conversation. Allows fast access to up-to-date piece you are working
on, instead of it being lost in the chat. It is created automatically when:
+ Significant and self-contained, typically over 15 lines
+ Something likely to be edited, re-used
+ Represents complex content that can stand alone without context
+ Content that user wants to reference later

Artifact examples:
+ Docs (plaintext, markdown)
+ Code snipper
+ HTML
+ SVG
+ Mermaid diagram
+ React components

PDG, Excel and PowerPoint work as simple files that can be downloaded, not as
Artifacts.

Example prompts:
+ Create a flowchart
+ Build interactive dashboard
+ Design landing page
+ Write a project brief template
+ (force) Create (or show) this as artifact

Best practices:
+ Be specific
+ Describe end user
+ Iterate incrementally
+ Request artifacts when needed

## Skills

[What are skills](https://support.claude.com/en/articles/12512176-what-are-skills).

Folders of instructions, scripts, and resources that Claude load dynamically to
improve performance on specialized tasks.

Skills can include executable code, thus, source must be trusted and the
content must be inspected.

Best way to create a Skill is through conversation:
+ Start a new chat with "I want to create a Skill for X"
+ Answer Claude's questions, upload reference material

Skills perform tasks, projects store knowledge. Thus, skill should include the
_how_ for repeatable tasks.

## Research

An advanced feature that trasforms Claude from conversational assistant to
systematic investigator. Thinking mode allows Claude to plan the approach
before acting, and agentic operation allows running multiple searches that may
be build on each other. Claude typically also includes citations to verify
information. _Web search_ must be enabled for Research to work.

Use cases:
+ Market analysis
+ Planning complex projects
+ Synthesizing information from multiple sources
+ Preparing briefing that requires current, verified information

Web search use cases:
+ Quick specific fact
+ Only one or 2 sources
+ Speed matter more than comprehensiveness

Thinking use cases:
+ Deep reasoning on complex problem that doesn't require external information
+ Mathematical, coding, logical problems
+ Answer comes from reasoning

Best practices:
+ Be specific about the goal
+ Specify desired sections or structures
+ Include relevant constraints
+ If unsure, work with Claude to make a better prompt before enabling Research

## Generative AI

AI that creates new content rather than classifying or analyzing existing
content. At its core is a prediction system.

Creation stages:
1. Pretraining on massing amount of data to learn patterns. End result is
   basically a powerful document completer. Without stage 2 AI simply continues
   on the prompted topic on a statistically higher path, e.g.  what is the
   capital of X - capitals of other countries, follow up questions, paragraph
   about object.
2. Fine-tuning to be safe, ethical and helpful. These come from human
   interaction, and a reward system. Helpfulness comes with some potential
   drawbacks: sycophancy (back down under light push back, even if first time
   was right), verbosity (default to longer answers due to that scoring more
   during training), overcaution (refuse safe request, if safety training was
   too conservative), loose confidence calibration (stated confidence is loosely
   coupled to its liability; confidence is hard to train).

Properties, each is a continuum - both strength and weakness:
+ Next Token Prediction - writes compellingly on one end, and hallucinates on
  the other. Mostly comes from the fact that some tasks and topics have been
  done numerous times, while others are new or obscure. The more precise claim,
  the more verification it needs. Maps to Discernment. Markov chain is the
  simplest form.
+ Knowledge - unless directed to analyze external source, knowledge is frozen
  at training cutoff; mainstream science, popular programming languages, and
  well-documented history has been extensively covered in training data, while
  rare topics, niche domain, post-cutoff events represent limitation. Connects
  to [Delegation](#4d-framework-for-ai-fluency).
+ Working memory - context window is limited just like human memory, and
  represents what model is currently paying attention to.
+ Steerability - in general models are very directable, but there is a gap
  between intended result by the user and actual result.
