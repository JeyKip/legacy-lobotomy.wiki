1. [What is Legacy Lobotomy?](#what-is-legacy-lobotomy)
2. [Short history of Legacy Lobotomy](#short-history-of-legacy-lobotomy)
3. [What is the primary objective of Legacy Lobotomy?](#what-is-the-primary-objective-of-legacy-lobotomy)
4. [Regarding the original code](#regarding-the-original-code)

## What is Legacy Lobotomy?

Legacy Lobotomy is the wild journey of a development team determined to make sense of an unruly legacy project. 
The project is our quirky experiment to transform an outdated and messy codebase into a modern marvel. With equal parts 
creativity and technical finesse, we'll slice through the tangled mess, simplifying and optimizing every line. Join us 
as we tame the code beast and bring order to the chaos!

## Short history of Legacy Lobotomy

Some time ago, a company I was working for undertook a small project with tight deadlines and a limited budget.
As is often the case, the project was needed yesterday, so the company didn't have enough time to thoroughly vet
developers. Consequently, they hired a few developers who claimed to be senior Python developers with expertise in Django,
and they began their work.

Three to four months later, the project was released on a staging environment, and the client asked some of their users
to test the system. However, the client was far from pleased with what they received. They reported numerous bugs and
complained about the system's sluggish performance. The manager assigned a Tech Lead to review the code and identify any
technical issues contributing to the poor quality.

After some time, the Tech Lead concluded that the code itself was in good shape, but the system's responsiveness and 
the reported issues could be addressed by upgrading the server's capacity. Frustrated, the manager approached me,
asking if I could verify the code's quality. What I discovered left me shocked: it was a chaotic mixture of business 
logic and data access, characterized by long, convoluted code, suboptimal use of serializers,
the notorious N + 1 queries problem, and poor design in API methods, business logic, and models. Moreover, there were 
glaring security vulnerabilities.

The development team was subsequently let go. Unfortunately, we didn't have the opportunity to address all these issues
because the client decided to terminate the project. Since then, some time has passed, and I've had the idea to document
all the problems with that project and demonstrate how it could have been transformed into a stable, functional system
through a step-by-step process.

## What is the primary objective of Legacy Lobotomy?

1. Begin by explaining the initial steps for handling a legacy Django project: configuring the local environment,
populating the database with test data, and analyzing the project's structure.
2. Demonstrate how to make incremental changes without causing disruptions or issues.
3. Illustrate how to effectively test various components of the system, identify problems, and resolve them.
4. Share insights on automating the testing process for the Django admin panel.
5. Guide through the process of refactoring complex business logic within the project.
6. As a special bonus, we will also cover the process of upgrading the Django version used in the project from 3.2.7 
to the latest stable version.

## Regarding the original code

I understand that some parts of the code might appear as if they were intentionally structured this way solely for 
the sake of this demonstration. It would have been difficult for me to believe that such code was authored by senior 
Python developers had I not seen the original repository. Here's a list of the changes I made for this project:

1. Removed two chat applications that had implementations for both peer-to-peer and group chats. The presence of 
two separate chat solutions raised a pertinent question: why were there two different chat solutions in the first place?
This question puzzled me as well, and upon reviewing the code, it became evident that the developers were uncertain
about how to integrate peer-to-peer and group chat capabilities into a single cohesive solution. Given the numerous
other issues within the project, I decided to leave the chat functionality untouched. Developing a comprehensive
chat solution is a complex topic that merits its own discussion. 
2. Updated all references to the client or the company with fictitious data.
