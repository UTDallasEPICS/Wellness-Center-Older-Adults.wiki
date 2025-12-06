# Prisma ORM Setup (Node.js/SQLite)

## Introduction

This page outlines the standard setup for using **Prisma ORM** with a **Node.js** backend utilizing a **SQLite database**. This configuration is optimal for development and simple applications, reflecting the current state of the project.

## What is Prisma ORM?
Prisma ORM is an open-source relational mapping tool often used in Node.js projects. It enables developers to construct a database schema, create and drop tables, and perform queries. When we refer to 'Prisma' here, we are referring specifically to the ORM, not other services like Prisma Accelerate or Pulse. If you want to read more about Prisma, you can check out their documentation at the link below:

[Getting Started with Prisma](https://www.prisma.io/docs/getting-started)

## Backend
The application runs in a **standard Node.js runtime**. This environment allows for direct file system access, which is necessary for the **SQLite database provider**.

# Prerequisites
Before beginning the setup, ensure your Prisma dependencies are all up to date. This can be done by running **`pnpm update`** (since your project uses pnpm).

### Prisma Schema
Your `schema.prisma` file is correctly configured for the **SQLite** provider and standard client generation. This configuration must remain for the project to run locally:

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
  previewFeatures = ["driverAdapters"] 
}

datasource db {
  provider = "sqlite" // Correctly set to SQLite
  url      = env("DATABASE_URL") // Points to the local .db file path (e.g., file:./mydb.db)
}
```
Created By: Deethya Janjanam
