# Introduction
In this page, we will discuss how to setup Prisma ORM to be compatible with Next.js functions running in the Edge runtime (such as middleware.ts). Before we get started, we will provide definitions for some terminology and outline the individual components involved with this setup.

## What is Prisma ORM?
Prisma ORM is an open-source relational mapping tool which is often used by Next.js projects managed by UTDesign EPICS. Its capabilities are extensive, including the ability to construct a database schema, create and drop database tables, query a database, and remove entries from a database. In this wiki, no knowledge of how to use Prisma will be required beyond knowing how to initialize the client. If you want to read more about Prisma you can check out their documentation at the link below:

