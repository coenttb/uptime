# uptime

Checks every 5 minutes from outside that each address answers as expected:

- https://coenttb.com/licenses/health answers 200 with `ok`;
- https://nl.rule.law/health answers 200 with an empty body.

Each address is its own job, with the status and body it must answer. A failure opens one issue labelled `down` for that address, which notifies the owner by email, and the next passing check of that address closes it. A server that does not answer within 20 seconds, after two retries, counts as down. Public because Actions minutes are free for public repositories; it names only public URLs.
