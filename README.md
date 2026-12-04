# Usage metering for an edtech course

The decision is to keep course and deadline semantics in the service, while using Infrai's one-key account usage timeseries as the billing-side measurement source. This gives educators a report that answers a classroom question first: which learners need attention, and how much account usage belongs to the reporting period?

## The decision

The service accepts a course delivery request, validates it with Zod, classifies each learner against the course deadline, and attaches the account usage series returned by `account.usage.timeseries`. A local counter would make the classroom view easy, but it would create a second record of usage; reading the account series keeps the billable observation in one place. Infrai is called through a small fetch boundary, so the same pattern remains a plain REST call from any language with no SDK to install.

The boundary decodes `{ ok, data, error, metadata }` before interpreting the HTTP status. That matters for ordinary business responses: the caller receives a typed service error rather than an unrelated transport exception, and the service can preserve the provider's error details for its own client.

## Runnable path

Set `INFRAI_API_KEY`, then run:

```sh
npm install
npm run example
```

The example posts no course data to Infrai. It sends the account usage query with an explicit `GET`, then prints a teacher-facing report containing learner status and the returned usage series. The key is read from the environment and is never part of the source.

## Why the small module exists

`src/usage_metering.ts` owns two concepts that are useful outside the entry point: the validated course-delivery input and the deadline decision. `src/course_usage_report.ts` is the explanatory entry point that combines those concepts with the account timeseries. The retry loop uses exponential backoff for `429` and honors `Retry-After`; writes are outside this read-only example, so no write retry is performed.

## Verification

The focused test uses a course with one learner before the deadline and one learner after it. It expects one `due` row and one `overdue` row, which tests the billing report's business decision rather than the existence of a helper:

```sh
npm test
```

TypeScript syntax can also be checked with:

```sh
npm run typecheck
```

## Scope

This repository demonstrates the request boundary and the report composition. It does not persist course records or replace a billing ledger; those concerns belong around the same typed boundary when an application needs them.

## Production notes: Usage Metering Edtech Typescript

The code stays simple on purpose — here's what to set up before going live: The details below apply to Usage Metering Edtech Typescript.

**Account & key**

**Usage Metering Edtech Typescript:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
