### Hi, I'm Berkay 👋

Full-stack software engineer in Istanbul. I build products end to end, from the database and API to the UI, and I use coding agents as a daily part of that work.

#### LinkTrack: a CRM for LinkedIn

I designed, built and run [LinkTrack](https://linktrackapp.com/?utm_source=github&utm_medium=profile) on my own. Recruiters and sales teams save LinkedIn profiles with a Chrome extension, track people on a pipeline and get reminded who to follow up with.

- **Chrome extension** (Manifest V3, Side Panel), published on the [Chrome Web Store](https://chromewebstore.google.com/detail/loocaiglhcpjgncdilngjpggpnmhjaon)
- **Web app**: Next.js 16, React 19, Tailwind CSS
- **API**: NestJS 11, PostgreSQL, Prisma
- Team workspaces with roles, subscription billing with signed webhooks, a public REST API and a Zapier integration
- 4,000+ automated tests across the API, web app and extension, run in CI on every pull request · English and Turkish

The code is private. How it was built, with the decisions and mistakes along the way: [case study](https://linktrackapp.com/case-study?lang=en).

#### How I work with coding agents

- Agents write and refactor code; I set the architecture and review their output before trusting it.
- A fix is not done until I have reverted it once and watched its test fail.
- When the same mistake happens twice, I turn it into an automated check. One example is a dead-code scanner, written after a refactor quietly switched off the product analytics for three months while the tests stayed green.

#### Open source

- [eachlabs/skills #6](https://github.com/eachlabs/skills/pull/6): a check that lists model names used in the skills but missing from the model catalog
- [awesome-sales-tools #34](https://github.com/ilyaspiridonov/awesome-sales-tools/pull/34): added LinkTrack to the CRM list (merged)
- [awesome-lead-generation #52](https://github.com/adops-tool/awesome-lead-generation/pull/52): added LinkTrack to the CRM and workflow automation list (merged)

#### Stack

TypeScript · C# · Node.js · NestJS · ASP.NET Core · React · Next.js · PostgreSQL · SQL Server · Prisma · EF Core · Redis · Docker

#### Contact

[LinkedIn](https://www.linkedin.com/in/berkayysimsek) · [linktrackapp.com](https://linktrackapp.com/?utm_source=github&utm_medium=profile)
