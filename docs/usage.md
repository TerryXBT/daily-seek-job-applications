# Usage Guide

This document explains the most practical way for other people to use this repository.

## Short Answer

The easiest path is:

1. fork or download the repository
2. make a private working copy
3. replace the placeholders with personal information
4. run the workflow from that local workspace with Claude Code, OpenAI-based agents, or a similar tool

## Recommended Usage Model

Treat the GitHub repository as the **template distribution point**, not as the thing the agent should blindly execute as-is.

The actual run should happen from a local working copy that contains the user's own:

- profile details
- resume names
- answer bank
- local file paths
- optional Notion configuration

## Should Users Just Paste the GitHub Link Into an Agent?

Usually no.

That is fine for reading the docs, but it is not the best way to use the workflow in practice because the public repo should not contain:

- real personal details
- real storage paths
- live credentials
- user-specific answers

A better approach is:

1. copy the repo locally
2. customize the template files
3. open that local folder in the agent tool
4. let the agent work from the customized local workspace

## Best Setup for Tools Like Claude Code or Similar Agents

The cleanest experience is:

1. clone or download the repo
2. duplicate it into a personal private folder if needed
3. fill in your own profile details and rules
4. review the templates carefully
5. run the agent against the local workspace, not the untouched public repo

## Information a User Must Supply

At minimum:

- name
- email
- phone
- location
- visa or work rights wording
- sponsorship wording if needed
- salary expectations
- resume file names
- target role keywords
- skip and review rules
- log paths

Optionally:

- Notion database setup
- extra answer-bank entries
- different cover letter styles by track

## Current Platform Advice

This public version should be presented as **SEEK-first**.

That is the most credible scope because:

- the workflow has been written around SEEK behavior
- the filters and examples are tuned for SEEK
- external platform differences can be large

If people want to extend it to LinkedIn or other job boards later, that is a valid future direction. It just should not be described as a tested feature today.
