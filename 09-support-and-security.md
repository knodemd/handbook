# 9 - Support and security

Where people ask for help, and what happens from the moment someone reports a security problem until
it is published.

## Help

| What | Where |
|---|---|
| A question, an idea or a bug | An issue in the repository it is about, with its form. When in doubt, [knode](https://github.com/knodemd/knode/issues) |
| Something with private data in it | [oss@knode.md](mailto:oss@knode.md) |
| A security problem | [Below](#a-security-problem), never a public issue |

**How fast:** Knode has one active maintainer ([decision 0018](decisions/0018-one-maintainer.md)), so
there is no promised time for help. What comes first is always the same: lost or damaged notes, then
something that no longer opens or syncs, then the rest.

Whoever answers:

1. Asks for the version, the system and the steps, never for the space or its notes. A made-up example
   that fails the same way is enough.
2. Turns what is confirmed into an issue with a definition of done ([chapter 3](03-how-we-work.md)), and
   links it in the answer.
3. Fixes the docs too when the answer should have been there.

## A security problem

It is private until there is a fix.

1. **Report.** With *Security > Report a vulnerability* in the repository, or by email to
   [oss@knode.md](mailto:oss@knode.md), as
   [SECURITY.md](https://github.com/knodemd/.github/blob/main/SECURITY.md) says.
2. **Acknowledge**, within three working days: that it arrived, and who is looking.
3. **Triage.** Repeat it with a made-up space, and give it a level:

   | Level | Such as | What it does to other work |
   |---|---|---|
   | Critical | Someone reads or changes notes from outside the computer, or a server can read them | Everything else stops |
   | High | An agent reads or writes a space it has no access to, or someone taken out of a space goes on reading | Next thing to do |
   | Normal | It needs the person's own account on the computer, or gives away little | Goes in the next version |

4. **Fix in private**, in a security advisory of the repository, with a test that fails without the
   fix. A change to permissions or encryption gets an independent review before it is merged, also here.
5. **Release** the fix. Until the first version is published, the fix goes to `main`, and people are told
   to build again.
6. **Publish** the advisory once the fix is out: what could happen, which versions, how to be safe, and thanks to
   whoever reported it, if they want. The [changelog](07-releasing.md) has a line under `Security`.

If the report says when it will be made public, that date is agreed with the person, not ignored. If the
problem is not one, they are told why.

A leaked key or token of the project is not a report: revoke it first, then find out how it got out.
