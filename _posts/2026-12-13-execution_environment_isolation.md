---
layout: post
title: "Execution Environment Isolation for AI Coding Agents"
author: "Sagiv Barhoom"
date: 2026-12-13
categories: AI
---

*Part 1 - Engineering Principles for AI-Assisted Development*

When we integrate AI coding agents into our development workflow, we allow them to perform operations that were previously performed directly by developers. These operations include writing code, installing dependencies, running scripts, executing tests, and working with databases.

When designing such a development environment, I would start with two isolation principles:

- **Execution Environment Isolation** - Where does the agent execute code, how is the environment isolated, and how can we return it to its initial state?
- **Resource and Access Isolation** - Which external systems and resources can the agent access, and what operations is it allowed to perform?

These two principles are closely related, but they address different problems.

An agent running inside an isolated virtual machine may still have access to a production database. An agent with limited database permissions may still execute code directly on the developer's workstation.

In this article, I will focus on the first principle.

## Understanding Execution Environment Isolation

Consider an AI coding agent working on a PL/SQL package used by an Oracle APEX application.

The agent receives the source code, makes the required changes, and runs a local validation script. In this example, it has no access to the production database.

There are two possible approaches. The agent can execute the validation script directly in the developer's existing environment. Alternatively, we can provide a dedicated execution environment containing the source code and the tools required for the task.

![Persistent and disposable execution environments compared](/img/posts/execution-environment-isolation/execution-lifecycle.png)

In the first approach, files and other local changes may remain in the developer's environment after the task is completed.

In the second approach, we can preserve the required artifacts and remove the execution environment, including its disposable local storage.

It is important to understand that removing the execution environment does not reverse changes already made to external systems.

A committed database transaction, a file written to persistent storage, or a commit pushed to a remote Git repository will remain.

## A Real-World Security Incident

In September 2025, a supply chain attack known as [Shai-Hulud](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/) affected hundreds of npm packages.

Malicious code was executed during package installation. It attempted to collect credentials available in the execution environment and use them to compromise additional packages.

Installing dependencies is a common operation in software development. It is also an operation that AI coding agents may perform as part of a development task.

<p style="color: #b91c1c;">Although the attack was not caused by an AI agent, it illustrates how execution environment isolation and restricted access to resources could reduce the impact of such an attack.</p>

## How This Principle Is Applied in Software Development

A practical example can be found in [GitHub Actions](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners).

Most GitHub-hosted runners provide a new virtual machine for each job. The source code is retrieved, dependencies are installed, tests are executed, and the required artifacts can be exported.

The next job starts in a new environment rather than inheriting the local state of the previous job.

A similar approach can be implemented within a development team using containers or virtual machines. These environments can run locally on the developer's workstation or on dedicated enterprise infrastructure.

As described in [NIST SP 800-190](https://csrc.nist.gov/pubs/sp/800/190/final), using containers does not automatically provide sufficient isolation. The level of isolation depends on the configuration and the threat model.

## Applying the Principle to Oracle and APEX Development

When working with Oracle, we need to consider both the environment running the development tools and the database executing the PL/SQL code.

A dedicated execution environment can include SQLcl, SQL*Plus, source files, and validation tools. Database tests are executed against a dedicated test database.

![Separate client execution and Oracle test database boundaries](/img/posts/execution-environment-isolation/oracle-test-environment.png)

To return the database to its initial state after testing, we can use mechanisms such as Flashback Database, storage snapshots, or backup and restore of database volumes.

In a previous article, [Running Oracle Database 26ai with Docker](https://www.sagiv-barhoom.me/oracle/2026/04/05/oracle_26ai_docker_setup.html), I described a local Oracle environment based on Docker.

Removing and recreating a container does not reset the database if its existing data volume is reused. The database recovery mechanism must therefore be part of the environment design.

### Using Oracle Multitenant

In an enterprise Oracle environment, another option is to use a dedicated Pluggable Database (PDB).

A test PDB can be cloned from a predefined baseline containing the required database objects and test data.

At the end of the development task, the PDB can be removed, recreated, or returned to an earlier state using Flashback PDB, subject to the required configuration.

This provides logical isolation at the database level without requiring a separate Oracle instance for every development task.

However, PDBs share instance and infrastructure resources. I would therefore consider a dedicated development CDB rather than hosting disposable test PDBs alongside production databases.

Oracle documents these recovery capabilities in [Backing Up and Recovering CDBs and PDBs](https://docs.oracle.com/en/database/oracle/oracle-database/19/multi/backing-up-and-recovering-cdbs-and-pdbs.html).

## Applying the Principle to Python Development

For Python development, we can create a temporary container or virtual machine containing the required Python version, dependencies, source code, and test files.

The environment should also contain a disposable copy of the data required for testing.

This data can be prepared using one of the following approaches:

- Synthetic data generated specifically for testing.
- Predefined test data fixtures.
- A copy of real data that has been appropriately prepared and masked for development purposes.

![Python execution environment with disposable test data and retained artifacts](/img/posts/execution-environment-isolation/python-test-environment.png)

The agent can modify or delete the local test data without affecting the original dataset.

When the task is completed, we preserve the required source code changes and test reports. The execution environment and its local copy of the test data can then be removed.

The next task starts from a known baseline.

It is worth mentioning that Python `venv` provides dependency isolation. It does not provide a security boundary. Code running inside a virtual environment can still access resources available to the operating system user.

## When Is Stronger Isolation Required?

Building and maintaining isolated execution environments introduces additional costs.

We need to prepare images, manage dependencies, allocate storage and memory, maintain test data, and preserve the required artifacts before removing the environment.

For a task that only modifies documentation or reviews source code without executing it, a restricted workspace may be sufficient.

When the agent installs dependencies, executes unfamiliar code, runs integration tests, or modifies database objects and data, a dedicated execution environment becomes more valuable.

The isolation mechanism should be selected according to the operations performed by the agent and the potential impact of those operations.

## Implementation Options

In a follow-up article, I plan to compare four technologies that can be used to implement this principle:

| Technology | Isolation layer |
|---|---|
| VirtualBox | Virtual machine |
| Docker | Operating system containers |
| Docker Sandboxes | MicroVM-based execution environment |
| Oracle PDB | Logical database isolation |

These technologies operate at different layers and can complement each other.

For example, we can isolate the execution of SQLcl and Python tools inside a container or virtual machine while using a dedicated Oracle PDB for database tests.

The comparison will focus on isolation boundaries, resource consumption, environment creation, recovery, operational complexity, and suitability for enterprise development.

## The Second Isolation Principle

Even when the execution environment is properly isolated, the agent may still have access to external databases, repositories, APIs, and other enterprise systems.

Controlling this access requires a separate set of security controls.

The second principle in this series will address **Resource and Access Isolation**.
