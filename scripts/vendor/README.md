# Pinned card renderers

The profile generator imports these standard-library-only renderers so the
desktop, mobile, static and accessible descriptions use one fetched snapshot.
The daily workflow calls the profile generator once instead of fetching each
service separately through a composite Action.

| Module | Upstream source | License |
| --- | --- | --- |
| `github_stats_card.py` | [github-stats-card-action at 52725a3 (v1.4.0)](https://github.com/Sagargupta16/github-stats-card-action/blob/52725a3d58d779ba5b74ac9b5c8a1d872e271308/github_stats_card.py) | [MIT](LICENSE.github-stats-card-action) |
| `leetcode_card.py` | [leetcode-card-action at 8dfd421 (v1.3.0)](https://github.com/Sagargupta16/leetcode-card-action/blob/8dfd4218765ff67e456a964bd034b9fa2472f6f4/leetcode_card.py) | [MIT](LICENSE.leetcode-card-action) |

Both files are copied without changes and drawn in their flat style. The
renderer passes the GitHub card its languages in the blue ramp, so the bar does
not use GitHub's own language colours. `fetch_stats()` returns `repo_stars`, which
gives the community cards their star counts without another request.

Both upstream copyright notices are retained with their original MIT licenses.
When updating these copies, record the new source revisions here, retain the
licenses, and run the profile tests and offline rendering checks.
