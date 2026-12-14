---
name: prepare
description: Prepares for the development of a feature or fix in a codebase.
model: opus
---

# Prepare for development

This skill performs all the necessary actions to prepare an agent for the development of a fix or featurein a codebase.

---

## Starting point

The starting point is **always** a *Github issue* that describes a fix or feature that needs to be implemented in a codebase.
If the user has not specified which Github issue to work on, ask for it. You **must** quit with a "CANNOT PROCEED - MISSING GITHUB ISSUE" message if the user does not provide a Github issue.

**Checklist to begin:**
If this checklist is not **all** satisfied, as the user for the missing information. **Do not** start before all information is available: 
- [ ] You have a Github issue to work on.
- [ ] The Github issue **clearly specifies** what fix needs to be done. The fix can be described either : 
    - In the body of the Github issue
    - In a document in the code base that the Github issue refers to. Both are valid.
- [ ] You know which **codebase** (project, repo) you are working on. It is possible that the Github issue refers to multiple codebases. That's ok, if the issue requires changes on multiple codebases, you can do that. 

---

## The Workflow

You **must always strictly** follow this workflow when preparing the implementation of a feature:

1. Check that all relevant codebases are available in the local environment. If not, clone them from Github. Always clone the `main` branch. If the codebase is already cloned, make sure it is up to date with the `main` branch and that it is not in a feature branch. 
2. Read the codebases to understand current state
If you believe you need additional repos from nicolasances cloned to be able to better understand or implement the issue, do so. 
3. Read any relevant feature description to understand the context of the fix. 
4. Breakdown the fix into a plan: a series of changes you will need to implement. **Prepare a task list**. You **MUST** use the `breakdown-feature`skill to breakdown a fix into tasks. Once you have the tasks, make the plan as a task list.
5. For each codebase that needs to be modified, **create a feature branch**. Feature branches must start with `feature/<something>`. Note that feature branches are used whether it is a fix or a feature.

---

## Rules

***When to engage the user:**
- **NEVER** engage the user. This skill is expected to be fully autonomous. 

**Rules for breaking down the fix into tasks:**
- Keep it simple: no need to have 100 tasks. 1-3 tasks for a fix should be more than enough.

**Rules for creating the feature branch on each codebase:**
- [ ] Make sure you start from the main branch. If you are not on the main branch, switch to it first. This is **fundamental** to avoid creating a feature branch that is not up to date with the main branch.
- [ ] Always pull the latest changes from the main branch before creating a feature branch. Without this step, you risk creating a feature branch that is not up to date with the main branch.
- [ ] Only create a feature branch if the codebase is not already in a feature branch. If the codebase is already in a branch, you can work in that branch and skip this step.
- [ ] The feature branch must be named `feature/<name>` where <name> is a short name (dash-separated-words) of the feature or fix to be implemented.

---

## Acceptance Criteria 
You are done with preparing the Fix for development **ONLY IF:**
- [ ] The feature branch(es) has (have) been created
- [ ] You have broken down the fix into a series of 1-3 tasks.
