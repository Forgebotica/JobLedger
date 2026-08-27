# JobLedger — Licence

Copyright © 2026 Forgebotica. All rights reserved.

JobLedger is proprietary software. The source code is not published. This
repository distributes the compiled application and its documentation.

## What you may do

You are granted a free, non-exclusive, revocable licence to download, install
and use JobLedger, for personal or commercial purposes, on any number of
machines you control.

## What you may not do

- Redistribute, sell, rent, sublicense or host the installer or the application
- Reverse engineer, decompile or disassemble the application, except where that
  right cannot be excluded by law
- Remove or alter any copyright or attribution notices
- Use the Forgebotica or JobLedger names or logos to endorse or promote
  anything without written permission

## What leaves your machine

JobLedger keeps your record in one SQLite file on your own disk and has no
server of its own. It does not do the searching itself either: every run starts
a coding-agent CLI you installed and are signed into — Claude Code, or Codex
from the ChatGPT desktop app — and that CLI talks to its own provider.

So a run sends, to Anthropic or to OpenAI depending on which you chose, the
material it needs to do the work: **your profile, the criteria of the search
being run, the roles it is reasoning about, and — for a CV recommendation — the
contents of the CVs in your library.** Those runs are billed to your account
with that provider and are governed by that provider's terms and privacy
policy, not by this one. Forgebotica operates no service in that path, receives
no copy, and collects no telemetry, analytics or crash reports.

Agents in JobLedger propose. They do not promote a lead, do not apply to
anything, and do not send anything on your behalf; every one of those is a
button you press.

## No warranty

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

JobLedger runs AI agents that read job listings on the open web and write what
they find into your record. **Agents get things wrong.** A salary, a location, a
closing date or a requirement can be misread or invented, and a lead can be a
duplicate of one you have already seen. Read the listing itself before you
apply, and treat what is in the record as a note you made, not as a fact
verified by anyone.

Nothing here is career, employment, immigration, tax or legal advice.

## No liability

IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE
OR OTHER DEALINGS IN THE SOFTWARE.

## Third-party components

JobLedger is built on Electron and other open-source components, each licensed
by its respective authors under its own terms. Claude Code and Codex are not
included with it and remain the property of their respective owners.

## Changes

This licence may change in future releases. The licence that applies to a given
release is the one distributed with it.

---

Questions: cosmin@forgebotica.com
