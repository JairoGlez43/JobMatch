# Project Overview

## What we are building
JobMatch — an AI-powered job-search assistant. It discovers job listings, scores
how well each one matches the user's professional profile, and generates a resume
tailored to a specific role, so applying to many jobs stops being manual and scattered.

## Who it is for
Technical job seekers who apply to many roles and want to prioritize the ones worth
their time. (Personal learning build — the concept is inspired by the JavaScript
Mastery "JobMatch" tutorial, but the implementation here is our own, written to
understand each piece.)

## The core problem it solves
Finding and prioritizing relevant roles is slow and manual: listings are scattered,
and it's hard to tell which ones actually fit before spending time applying.

## Primary user goals (in priority order)
1. Set up a profile (manually, or auto-filled from an uploaded resume PDF).
2. Search for jobs by target role/location and get them scored against the profile.
3. Review matched jobs in a filterable dashboard and open any role for the full breakdown.
4. Generate a resume tailored to a specific job description.

## What is explicitly OUT of scope (for now)
- No team/multi-user accounts — single user, own data.
- No mobile native app.
- Assisted auto-apply is a STRETCH/experimental feature, built last and kept optional.

## Success looks like
A user can set up a profile, search a role, and get a ranked list of scored matches —
each with a transparent "why this score" breakdown — in a single sitting.
