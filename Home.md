<div align="center">
  <p><a href="https://openfga.dev"><img src="https://raw.githubusercontent.com/evansims/openfga-php/main/.github/openfga.png" width="100" /></a></p>

  <h1>OpenFGA PHP SDK</h1>

  <p>Stop writing authorization logic. Start asking questions.</p>

  <p><code>composer require evansims/openfga-php guzzlehttp/guzzle</code></p>
</div>

<p><br /></p>


<p><br /></p>

## Getting started

Build your authorization integration

- [Introduction](Introduction)<br />
  Start here to get your first authorization check working.
- [Installation](Installation)<br />
  Install the SDK with an HTTP client, and configure the client for your environment.
- [Authentication](Authentication)<br />
  Connect with a pre-shared key or client credentials, and keep your credentials out of logs.


<p><br /></p>

## Essentials

Learn the core concepts and patterns

- [Stores](Stores)<br />
  Manage authorization stores for multi-tenant applications and environment separation.
- [Authorization Models](Models)<br />
  Learn how to define your permission rules using OpenFGA's intuitive DSL.
- [Relationship Tuples](Tuples)<br />
  Understand how to grant and revoke specific permissions between users and resources.
- [Permission Queries](Queries)<br />
  Check one permission or many at once, list the objects a user can access, find the users with access, and expand relationships.
- [Assertions](Assertions)<br />
  Define test cases to verify your authorization model.


<p><br /></p>

## Features

Explore advanced features and patterns

- [Helper Functions](Helpers)<br />
  Simplify your code with convenient helper functions for common authorization operations.
- [AuthZEN](AuthZEN)<br />
  Answer AuthZEN evaluation and search requests from gateways and services with OpenFGA's experimental AuthZEN endpoints.
- [Concurrency](Concurrency)<br />
  Write thousands of tuples quickly by splitting them into chunks, sending chunks concurrently, and handling chunks that fail.
- [Exceptions](Exceptions)<br />
  Handling errors and exceptions in your authorization system.
- [Integration](Integration)<br />
  Integrating OpenFGA with your existing systems and frameworks.
- [Observability](Observability)<br />
  Trace and measure every call you make and every request the SDK sends with OpenTelemetry, or listen to its events in plain PHP.
- [Results](Results)<br />
  Building robust applications with proper response handling using the SDK's Result pattern.
- [Retries and limits](Retries)<br />
  Know which failures the client retries, bound how long it waits, and limit how much it reads.
