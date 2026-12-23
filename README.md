<p align="center">
  <img src="assets/banner.svg" alt="ask-github: say what you need in plain words, get the best GitHub repo or AI skill" width="100%">
</p>

<p align="center">
  <a href="https://github.com/DevPanchal38/ask-github/actions/workflows/test.yml"><img src="https://github.com/DevPanchal38/ask-github/actions/workflows/test.yml/badge.svg" alt="Test status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ffc83d" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/python-3.8%2B-3776ab" alt="Python 3.8 or newer">
</p>

There's a repo for almost everything. Finding it is the hard part, because GitHub search only matches
words, and you have to know the expert ones.

**ask-github** is a free skill for Claude Code and other AI agents. It finds open-source tools, free
alternatives to paid apps, and AI skills. You describe the job, and your agent works out the right words,
searches GitHub, reads the best candidates and tells you which one to pick.

<p align="center">
  <img src="assets/demo.gif" alt="Demo. Asked for a free alternative to Photoshop, it picks GIMP and also suggests Photopea, Krita and Compositor. Asked if Compositor can be trusted, it says OK, with care, because the project is only about three months old." width="100%">
  <br>
  <sub>Real answers from December 2026, shortened and sped up. A real one takes about half a minute.</sub>
</p>

| You type into GitHub | You get | What an expert types | They get |
|---|---|---|---|
| make my 3d file smaller | 3 results, none useful | mesh optimization | [meshoptimizer](https://github.com/zeux/meshoptimizer) |
| map scrapping tool | Tiny or unrelated repos | google maps scraper | [google-maps-scraper](https://github.com/gosom/google-maps-scraper) |

## Example

A real answer from December 2026, shortened:

> **You:** map scrapping tool
>
> **Best pick: [gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper)** · ★ 8,931 · MIT · updated Dec 2026<br>
> Turns Google Maps searches into a spreadsheet of business names, phones, websites and ratings. Free, no API key. Best if you're comfortable with a terminal.
>
> **Also good: [userisaziz/google-maps-leads-scraper](https://github.com/userisaziz/google-maps-leads-scraper)** · ★ 400 · MIT · updated Dec 2026<br>
> Pick this one if you don't code. It's a normal desktop app.
>
> **Also good: [omkarcloud/google-maps-scraper](https://github.com/omkarcloud/google-maps-scraper)** · ★ 4,072 · MIT · updated Dec 2026<br>
> A desktop app too, but the free plan stops at 200 searches a month.
>
> Scraping may go against Google's terms, so check its rules first.

## Install

You need [Python](https://www.python.org/downloads/) 3.8 or newer. There's nothing else to set up.

**Claude Code**

```
/plugin marketplace add DevPanchal38/ask-github
/plugin install ask-github@ask-github
```

**Codex, ChatGPT and other AI agents** (needs Node.js, not tested on every agent yet)

```
npx skills add DevPanchal38/ask-github -g
```

Keep the `-g`. It installs the skill for all your projects, not only the folder you're in.

Then start a new chat and call the skill by name instead of pasting its folder path. In Codex, type
`$ask-github` and your request. In ChatGPT, type `@` and pick it. If it doesn't show up, restart the app.

## Use

Ask in normal words, in any language:

- "map scraping tool"
- "skill for ChatGPT to write YouTube scripts"
- "free app to remove photo backgrounds"
- "what library should I use to read PDFs in Python?"
- "free alternative to Photoshop"
- "is this repo good? https://github.com/owner/repo"

If Claude Code starts making something new instead of searching, call the skill by name:

```
/ask-github:ask-github skill for ChatGPT to write YouTube scripts
```

## How it works

1. **Translates.** Your agent turns your words into two or three expert searches.
2. **Searches.** A small script asks GitHub, and the [skills.sh](https://skills.sh) directory for AI skills. It merges the results and drops archived repos.
3. **Reads.** Your agent opens the README of the top few to check what they do and what they really cost.
4. **Recommends.** You get one best pick, a few alternatives and any warnings.

**Asking for a free alternative?** It also looks up the famous ones by name, because GitHub's search
often misses them.

**Asking about one repo?** You get a verdict: good, OK with care, or avoid. It looks at how old the repo is,
who works on it, whether it has a ready-made download, what it really costs, and signs of a fake.

## Good to know

- **It's free.** There's no server and no paid service behind it. Your own AI agent does the thinking.
- **It never installs or runs what it finds.** You get links, and you decide.
- **It warns you** about tricky licenses, old projects, brand-new or little-known repos and hidden limits.
- **It can't promise a repo is safe.** It reads the project's page and public facts, not its code.
- **It can miss things.** It finds public repos by name, description and topic, not by their code.
- **Search limit.** GitHub allows 10 searches a minute, enough for two or three requests. When it runs out,
  the script waits up to a minute. Checking one repo has its own limit, about 20 an hour. For more, log in
  with the [GitHub CLI](https://cli.github.com/) or set `GITHUB_TOKEN`. A token with no extra permissions is
  enough.
- **Privacy.** Your search keywords go to GitHub, and for skill searches also to skills.sh. Your GitHub
  login only goes to GitHub.

## Use the script on its own

```
python skills/ask-github/scripts/search.py --repo "mesh optimization" --skill "3d model"
python skills/ask-github/scripts/search.py --read zeux/meshoptimizer
python skills/ask-github/scripts/search.py --check zeux/meshoptimizer
```

On Mac and Linux, type `python3` instead of `python`.

## Contribute

Did it pick badly? [Open an issue](https://github.com/DevPanchal38/ask-github/issues/new) with the words
you used and the repo you expected. That's the most useful help you can give.

To run the tests:

```
python -m unittest discover tests
```

Set `LIVE=1` to also test against the real GitHub.

## License

[MIT](LICENSE). This is an independent project, not made or endorsed by GitHub.
