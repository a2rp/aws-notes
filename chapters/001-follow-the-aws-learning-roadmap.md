# Chapter 001 - Follow the AWS Learning Roadmap

## What you will learn

This chapter shows how to study AWS in a steady order, connect each new service to a real problem, and practice without creating a confusing pile of resources. AWS is a large cloud platform. You do not need to memorize every service before building anything. Start with the common building blocks, then add services when a project needs them.

## A simple picture of cloud computing

Imagine a small online store. It needs a computer to run its application, a place for product photos, a database for orders, a network so customers can reach it, and security controls to protect data. In a traditional office, a team buys and maintains physical machines. With cloud computing, the team requests computing resources from a provider and manages them through a console, command line, or code.

A useful learning path moves from general ideas to hands-on design:

1. Learn what cloud services are and how responsibility is shared.
2. Secure the account and understand identity, permissions, and cost.
3. Learn networking, including private networks, subnets, routes, and traffic rules.
4. Run compute workloads and choose storage and databases.
5. Build event-driven and serverless applications.
6. Add containers, delivery, security monitoring, and operations.
7. Automate infrastructure, control cost, and practice recovery.
8. Combine the ideas in projects and review what you learned.

The order matters because later services use earlier ideas. For example, an application server needs a network location, a security policy, compute, logs, and often a database.

## Learn by building a small example

Use one imaginary project throughout the course: a book club website. Members can browse books, submit reviews, and see upcoming meetings.

- The website's files can be stored as objects.
- An application can run on a virtual machine or as functions.
- Member and review records need a database.
- A private network limits which systems can communicate.
- Identity and permissions decide who can change resources.
- Logs and metrics help explain problems.
- A budget helps prevent surprise charges.

As you learn each topic, ask: What problem does this service solve? What does it need to connect to? Who can access it? How will I observe it? What might it cost? How can I remove it safely?

## A beginner-friendly practice routine

For each chapter, use this cycle:

1. Read the goal and identify unfamiliar words.
2. Draw the system or data flow before touching a console.
3. Trace each example with a small made-up input.
4. Re-create the example in a sandbox or local notes, changing one value at a time.
5. Answer the exercises without looking, then compare with the worked answers.
6. Complete the challenge and explain why the solution works.
7. If you create real cloud resources, record their names and remove temporary resources after practice.

A short, repeated practice session is more useful than copying commands without understanding them. Never paste credentials into notes or sample code. Use placeholders such as `<account-id>` and `<region>`.

## Example: turn a broad goal into steps

Goal: “Make the book club website available to readers.”

Break it down:

- What content is public, and what data is private?
- Where should website files live?
- Which application component receives a review?
- Where should reviews be stored?
- Which network paths should be allowed?
- How can an operator tell whether requests are failing?
- What should happen if a component stops working?

This converts a vague goal into smaller questions. Each question maps to concepts you will study. You do not need to choose every service on day one.

## Common beginner mistakes

- **Memorizing service names first:** learn the need a service addresses, then learn its name.
- **Building without a cost plan:** understand the pricing dimensions and check current billing information before creating resources.
- **Using broad permissions for convenience:** grant only the actions and resources needed for a task.
- **Skipping networking:** compute and databases still need controlled communication paths.
- **Leaving practice resources running:** keep a resource checklist and clean up when finished.
- **Copying a design without its assumptions:** workload size, security needs, availability, and budget all affect the right design.

## Exercises with answers

### 1. Put these subjects in a sensible learning order: monitoring, account security, cloud foundations, networking.

**Answer:** Cloud foundations, account security, networking, then monitoring. Monitoring can be introduced earlier, but this order gives the learner context, safe access, and connectivity concepts first.

### 2. A book club site needs to keep private member email addresses. Name three questions to ask before choosing services.

**Answer:** Who needs to read the addresses? Where will the data be stored and encrypted? How will access be logged and reviewed? Other good questions include backup requirements and retention period.

### 3. Why should a learner use placeholders for account identifiers and credentials in notes?

**Answer:** Notes may be shared or committed to version control. Placeholders teach the command shape without exposing account details, passwords, keys, or tokens.

### 4. A learner has copied a deployment command but cannot explain what it changes. What should they do before running it?

**Answer:** Identify the target account and region, inspect the command's options, understand the resources it creates or changes, estimate possible charges, and practice in a safe environment. If the effect is still unclear, do not run it yet.

## Solved coding challenge: make a learning checklist

Write a small language-neutral program that accepts a list of learning topics and prints each one with a checkbox. Example input:

~~~text
["cloud foundations", "identity", "networking"]
~~~

Expected output:

~~~text
[ ] cloud foundations
[ ] identity
[ ] networking
~~~

### Solution in Python

~~~python
topics = ["cloud foundations", "identity", "networking"]

for topic in topics:
    print(f"[ ] {topic}")
~~~

The loop visits each topic once. The output marks every topic as not yet completed. To show completed work, store a status alongside each topic and print `[x]` when the status is true.

## Key takeaways

A good AWS learning path starts with foundational ideas, account safety, networking, and cost awareness. Then it builds toward compute, storage, data, application patterns, operations, and architecture. Tie each topic to a small project, practice actively, and understand the effect of every resource you create.

## Further reading

- [Official documentation](https://docs.aws.amazon.com/) - consult the primary documentation for this chapter topic and current details.
