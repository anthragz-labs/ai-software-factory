# Recording current-session friction

Use this guidance only when a participating skill or the host can observe concrete friction in the current
conversation. Do not claim background monitoring or complete history access.

## What qualifies

Record a specific, observable event such as repeated correction after a misunderstanding, a failed operation that
blocked progress, or explicit user frustration. Do not infer friction from ordinary clarification, disagreement,
or a preference. Record one item per event and do not repeatedly interrupt the user for the same issue.

## Where and what to record

Append to the current user's `~/.ai-software-factory/retro.md`. Resolve `~` in the active environment: Windows
and WSL have separate user homes and separate trackers. There is no path override.
If the parent directory or file is missing, create only the required directory and tracker file, then verify the
append succeeded.

Record a concise date, the observable friction, its impact when clear, and a session reference when available.
Redact secrets and omit credentials, personal data, full transcripts, and unrelated conversation details. If
evidence cannot be summarized safely and accurately, do not record it.

Automatic minimal recording is the agreed exception to approval before writing. Do not use it to start a
retrospective, apply an improvement, or share information externally; those actions still require the user's
agreement or approval.

## Notify and handle limitations

After recording, tell the user that an item is outstanding. Avoid repeated notifications for the same event.
Offer `/sf-retro` at most once for that event, and do not repeat the offer if the user declines or defers it
unless new, distinct friction occurs. Do not start a retrospective automatically.

If the tracker path, file-write capability, or accessible session reference is unavailable, state what could not
be recorded and why. Never claim a successful write after a failure. Explain that only participating skills or
host capabilities can observe friction and offer an on-demand review of accessible current-session history.
Windows and WSL may not share history or tracker access. Concurrent writes to the Markdown tracker are not
guaranteed safe; disclose that limitation and avoid claiming conflict-free concurrent updates.
