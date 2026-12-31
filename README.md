# ScriptHaul for Python

Dependency-free, synchronous ScriptHaul API client for Python 3.9+. MIT licensed.

```sh
pip install scripthaul
```

Issues and pull requests are welcome in this repository; the API itself is documented at [api.scripthaul.com/docs](https://api.scripthaul.com/docs).

```python
from scripthaul import ScriptHaul

client = ScriptHaul(api_key="sh_live_...")
transcript = client.transcript("dQw4w9WgXcQ")
print(transcript.meta.cache, transcript.meta.credits_charged)  # HIT 0
videos = client.videos("https://www.youtube.com/@example")
job = client.jobs.create(input="https://www.youtube.com/@example").wait()
```

## Transcripts and languages

```python
in_spoken_language = client.transcript("jNQXAC9IVRw", language="original")
print(in_spoken_language["language"]["delivered"])  # the language spoken in the video
```

`language` is `en` when you leave it out. `original` (or `und`) asks for the captions in the language spoken in each video; the answer then shows `und` as the requested language and the real one as the delivered language. It works in `client.jobs.create()` and `client.monitors.create()` too.

`translate=True`, on a transcript or a job, asks for the requested language when YouTube declines to translate the captions. A job created with it shows what its translations cost in `translation_credits`. A transcript delivered this way costs 300 credits per started 10,000 characters of transcript (at most 1,500), on top of the delivery credit; nothing extra is charged when it cannot be delivered. Transcripts longer than 50,000 characters are not covered: they arrive in the original language.

## Discovery

Search YouTube or one channel for one credit per delivered page. Identical requests within 60 seconds are free retries. Channel resolution and the latest 15 channel or playlist entries cost zero credits; latest entries come from a feed cached for ten minutes.

```python
page = client.search("climate science", type="video", channel="@TED")
print(page["results"], page.meta.credits_charged)  # video results include cached: True/False
if page["has_more"]:
    next_page = client.search("climate science", type="video", channel="@TED",
                              continuation=page["continuation"])
channel = client.channels.resolve("@TED")
latest = client.channels.latest(channel=channel["channel_id"])
playlist_latest = client.channels.latest(playlist=channel["uploads_playlist_id"])
```

`type` accepts `video` (default), `short`, `channel`, `playlist`, or `movie`. Without `channel` you can also sort and filter:

```python
popular = client.search("climate science", sort="views", upload_date="month",
                        duration="long", features=["subtitles", "hd"])
```

`sort="views"` is YouTube's popularity order, close to but not strictly by views; for a strict order, sort the results by `view_count` yourself.

Keep continuation strings unchanged and repeat the same query, type, and channel; `sort` and the filters may be left out on the next pages. Resolve a handle first and pass its `channel_id` to latest uploads so that reading the feed needs no Data API call. `examples/discovery.py` requests two search pages, one credit per delivered page.

## Video details and channel pages

These calls read a video or a channel's page from YouTube. Each answer costs one credit, an empty list included, and a failed call costs zero. The same call within five minutes is free. A free key gets 100 of them per UTC day and a paid key 20,000.

```python
video = client.video_details("jNQXAC9IVRw", include=["captions", "related"])["video"]
print(video["view_count"], video["like_count"], video["chapters"])

profile = client.channels.info("@TED")
most_viewed = client.channels.videos("@TED", tab="videos", sort="popular")
if most_viewed["has_more"]:
    # The continuation knows its tab and its order.
    client.channels.videos("@TED", continuation=most_viewed["continuation"])
playlists = client.channels.playlists("@TED")
posts = client.channels.posts("@TED")
home = client.channels.sections("@TED", tab="home")
```

`tab` is `videos`, `shorts` or `live` for `channels.videos()`, and `home`, `podcasts` or `releases` for `channels.sections()`. `sort` is `latest`, `popular` or `oldest`. Pass a `continuation` whole and unchanged, to the same method and with the same channel; anything else raises `InvalidInput` with `code="invalid_continuation"`. An upcoming stream has its start in `scheduled_at`, in UTC. A field is `None` when YouTube does not say. `available: False` means the channel has no such tab.

To list every video of a channel, use `client.videos("https://www.youtube.com/@TED")`. It returns up to 500 videos at a time for zero credits.

## Library and monitors

Library coverage and scoped passage search cost zero credits. Fetch any missing transcripts through a normal job first; each successful cold delivery costs one credit. Captions become searchable when you check coverage or search the channel or video. Search supports quoted phrases and prefix terms and requires one channel or video scope.

Coverage reports `counts.uncaptioned` for known `no_captions` or `unavailable` videos without a searchable index. Those videos are excluded from `missing` and `counts.cold`; an existing index takes precedence. `complete: true` means the source snapshot is complete and nothing indexable is missing, so it can coexist with a positive uncaptioned count. Report that count without promising captions for every video.

```python
coverage = client.library.coverage(channel="@TED")
passages = client.library.search('"solar energy"', channel="@TED", limit=10, offset=0)
print(passages.meta.library_coverage)  # indexed/known, for example "37/412"
watched = client.monitors.create(channel="@TED", auto_fetch=False)
monitors = client.monitors.list()
monitor = client.monitors.get(watched["monitor"]["id"])
client.monitors.cancel(watched["monitor"]["id"])
```

Coverage also accepts `playlist` instead of `channel`; passage search accepts `video_id` instead of `channel`. Monitors accept either `channel` or `playlist`, plus `language`, `fallback`, and `webhook_url`. Set `auto_fetch=True` to authorize ordinary billable transcript jobs for new uploads; monitoring itself costs zero credits. The executable `examples/library.py` uses `auto_fetch=False` and cancels its monitor before exiting.

Monitor creation resolves handles on the server through the channel-resolution allowance; direct UC IDs need no resolution call. Each `monitors.create()` generates one idempotency key and reuses it for retries. To recover a creation across separate calls, pass `client.monitors.create(channel="@TED", idempotency_key="my-watch-creation")`. An explicit key must be a nonblank header-safe string of at most 128 characters; invalid keys fail locally. Keys are sent only in the `Idempotency-Key` header. A new watch returns status 201 and `idempotent: false`; replaying a key or creating an already active/paused account source returns 200 and `idempotent: true`, with the existing monitor unchanged. Replaying a key still returns that original monitor after cancellation; use a fresh key for a replacement.

## Response metadata

Every successful JSON body is returned as an `ApiResponse` (a `dict`) whose `meta` attribute carries the header contract: `cache` (`HIT`/`MISS`), `credits_charged`, `credits_balance`, `rate_limit`, `request_id`, `library_coverage`, and `status`. It is an attribute, not a key, so it never appears in `json.dumps` or in dict iteration. Jobs expose the same object as `job.meta`, refreshed on every read.

## Errors

API failures are subclasses of `ScriptHaulError` named exactly after the server's `errorClass`. Every exception has `error_class`, `code`, `status`, `retryable`, `retry_after` (seconds, from `Retry-After` or the envelope), `request_id`, `docs_url`, and `details`.

`NotFound` with status 404 and code `feed_not_found` means YouTube returned 404 for a well-formed channel or playlist RSS feed. Latest uploads and monitor creation raise it without automatic retries; check the source ID before trying again.

Failures the server never saw use client-only classes whose `error_class` is `None`, so a local problem is never mistaken for a relay verdict: `ClientNetworkError` (`code="network_error"`, the socket failed), `ClientTimeout` (`poll_timeout` or `job_wait_timeout`, the client's own budget ran out), and `JobPaused` (`job_paused`). All three are `retryable`.

## Retries and polling

POST requests are retried only when they carry a valid `Idempotency-Key`; an unkeyed POST gets one transport attempt even if the connection fails or the response is retryable. Both `jobs.create()` and `monitors.create()` supply stable keys. `job.cancel()` has no key and is not automatically retried.

Retryable requests use `max_retries` (default three) for network failures, 502, 503, and retryable 429 responses. YouTube and channel search, video details and the channel page calls have a stricter limit of **at most one retry** in all, even when `max_retries` is higher. `max_retries=0` disables that retry too. The request stays unchanged. Other GETs, including library search, retain the configured limit. A response whose envelope says `retryable: false` (every daily cap, and the per-key rpm guard) is raised immediately with `retry_after` preserved; so is one whose `Retry-After` exceeds `max_retry_after` (default 30 s). Transcript 202 responses are polled along the API's `poll_url` (same origin only) up to `max_polls` times.

`job.wait()` polls until the job is `completed`, `failed`, or `cancelled`. A `paused` job stops the wait: `InsufficientCredits` (`code="job_paused_insufficient_credits"`, with `pause_reason`, `credits`, and `job` in `details`) when the account must buy credits, otherwise `JobPaused`. Pass `wait_through_pauses=True` (per call or on the client) to keep polling instead. `job.cancel()` releases the unsettled reservation.

## Key handling

`repr(client)`, `str(client)`, and `vars(client)` show only the 12-character display prefix (`client.key_prefix`); the full key is reachable as `client.api_key` and is sent solely as `Authorization: Bearer` to `base_url`. The client refuses cross-origin poll URLs and never follows redirects.
