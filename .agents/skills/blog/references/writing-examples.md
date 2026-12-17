# Examples of editorial choices

These are original illustrations of technique. They describe no personal history of the author. Adapt the reasoning to the current subject and use the author's own words when available.

## A release as a reason to look back

> I’ve been waiting for ty to reach 1.0. One reason goes back to a setting in isort.
>
> ```toml
> [tool.isort]
> profile = "black"
> ```
>
> The setting makes sense once you look at a long import. Sorting the names can mean rewriting the statement across several lines. Black has an opinion about where those lines should break, too. The profile gives isort a set of choices that works with Black.
>
> That’s one small decision I can leave behind when I use Ruff for both jobs. I wanted to see how many of the other decisions in a Python project have become that simple.

The author supplied the anticipation. The setting gives readers something concrete to examine. The last sentence opens a larger question. Verify release status before choosing tense. A section on type checking could then show why replacing a checker requires a different kind of comparison.

## A failure the reader can reproduce mentally

> Three events share a timestamp. Their IDs are 83, 82 and 81, and the query sorts by timestamp and then ID, both descending. The first page ends at 82.
>
> Asking for older timestamps skips 81. Including the timestamp brings back 83 and 82 too. The cursor needs to tell us how far we got through that group.
>
> With non-null sort keys and a unique ID, PostgreSQL can express that position directly with `WHERE (created_at, id) < ($1, $2)`.

The two obvious fixes have different consequences. The reader can see why the second key matters before encountering the SQL.

## An opinion with a reason to change it

> For a service that handles a few jobs a minute, I’d start with the jobs table we already have. The question I’d watch is how long the oldest ready job has been waiting.
>
> Queue length alone can hide a problem here. A worker that always picks the newest job can keep the queue short while one old job waits all afternoon.

A preference becomes useful when the author explains what they would watch and why. Use first person only if the preference is theirs.
