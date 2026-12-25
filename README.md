# mathlib.org

This repository builds and deploys <https://mathlib.org>.
At the moment, the site consists of a subset of pages from [leanprover-community.github.io](https://github.com/leanprover-community/leanprover-community.github.io) (LPC), served at the root.

The sources live in `community/`, and can be compared to the source repo using `diff -r`.

## Migration status

See [MIGRATION-CHECKLIST.md](./MIGRATION-CHECKLIST.md) for a list of pages and their status in this repo.

Currently both sites serve most of the migrated pages. The other site is replacing its copies with redirects here in batches, starting with the eleven pages that no open PR there touches, in [leanprover-community.github.io#940](https://github.com/leanprover-community/leanprover-community.github.io/pull/940), and the style guide and naming conventions in [leanprover-community.github.io#920](https://github.com/leanprover-community/leanprover-community.github.io/pull/920).
The other pages will follow once the open PRs that edit them there are dealt with.

`community/` is a copy of the LPC repository's `lean4` branch, last synced at `837dbf67`, with these deliberate exceptions:

- `.github/` is not copied, and neither is `deploy.sh`.
- `README.md` is this repository's, not LPC's, and `robots.txt` and `opensearch.xml` are deleted: `build.sh` writes the former, and the latter pointed browser search at a Lean 3 endpoint that 404s.
- The templates and data files for pages that were not migrated are deleted, and `make_site.py` has the code that reads them commented out.
- `templates/lean_projects.html` differs from LPC's, and relies on active Mathlib projects listed in `data/downstream_repos.yml` (migrated from Mathlib).
- `data/menus.yaml` links to the unmigrated pages by absolute URL, and so do the pages that were migrated.
- `LICENSE` has been copied to the root of this repository, and `templates/cite.md` points there rather than to the other repository's copy.
- The site is named "Mathlib" rather than "Lean community" in `templates/_base.html`, and the front page is currently a placeholder where references to Lean have been replaced with mathlib: `templates/index.html` has no community logo, and `data/presentation.md` has its own heading and opening paragraph.

Re-syncing is not a plain overwrite any more, because that would restore the deleted files.
The following commands apply the upstream diff instead, from the root of this repository with an up-to-date checkout of that one next to it:

```
up=../leanprover-community.github.io base=837dbf67
# Files upstream added, deleted or renamed: these are left for you to decide on.
git -C "$up" diff --name-status --diff-filter=m "$base"..lean4 -- . ':!.github' ':!deploy.sh'
# Upstream's changes to the files that exist here, except pages that became redirects to here.
git -C "$up" diff --name-only --diff-filter=M "$base"..lean4 -- . ':!.github' ':!deploy.sh' |
  while read -r f; do
    [ -e "community/$f" ] || continue
    if git -C "$up" show "lean4:$f" | grep -q 'rel="canonical" href="https://mathlib.org/'; then
      echo "skipped, now a redirect to mathlib.org: $f" >&2
      continue
    fi
    printf '%s\0' "$f"
  done |
  xargs -0 -r git -C "$up" diff "$base"..lean4 -- |
  git apply --3way --allow-empty --directory=community
```

The second command leaves conflict markers where there are clashes.
It skips changes to the pages that were not migrated, and to the pages LPC has replaced in place with a redirect to this site, which it names.
Of the files the first command lists, new pages may belong here, and deleted pages are usually pages that moved here and became a redirect in LPC, so they should be kept in this repo.
Their redirects are listed as added, and should be skipped.
For the same reason, drop any change that points a link at mathlib.org: here it stays relative.
Likewise keep the sidebar's "Licence" item in `data/menus.yaml` as `cite.html#Licence`, which LPC points at its own `LICENSE`.
Then update the commit named above.

### SEO strategy

Search engines may index every page here now that we have removed the `noindex` tags from the pages on this site.
They were removed because they are incompatible with having redirects from `leanprover-community.github.io` to this page: Google follows a redirect to its target, and a noindex target drops the page from search results under both URLs.
In the interrim, while both copies of the website pages are live, search engines will pick one of them to show.

`robots.txt` allows everything. A `Disallow` would not keep a page out of search results in any case: it stops crawlers reading the page, and Google may still list the URL.

## Building

```
./build.sh          # into _site/
./serve.sh          # the above, then serve it on http://localhost:8000
```

`serve.sh` builds for `http://localhost:$PORT` so that internal links work locally; they are absolute, so a build made for mathlib.org is not browsable from disk.

### Dependencies

- Python 3.11, as CI pins. (TODO: 3.13 and 3.14 appear to produce byte-identical output from the same `requirements.txt`, so we may be able to upgrade the Python version).
- `pip install -r community/requirements.txt`
- [`bibtool`](https://github.com/ge-ne/bibtool), optional: without it the build prints a warning and copies `lean.bib` unprocessed.

The build downloads data from the GitHub API, the mathlib4 docs, `mathlib_stats`, 1000+ theorems and the review dashboard, so it needs network access and takes a few minutes. `community/data/header-data.json` alone expands to about 1.1 GB. Setting `NODOWNLOAD=1` reuses whatever `community/data_cache/` already holds, which is much faster.

Four optional variables are currently safe to omit, and only the first still changes the output:

| Variable | Without it |
| --- | --- |
| `GITHUB_TOKEN` | API rate limits are hit quickly |
| `MAP_ZULIP_EMAIL` | no effect; the Zulip scrape this and `MAP_ZULIP_KEY` enabled is commented out alongside `meet.html`, its only consumer, so nothing reads either |
| `MAP_ZULIP_KEY` | as above, and the two are only useful together |
| `QUEUEBOARD_REVIEWER_INTERESTS_API_URL` | no effect; likewise for the reviewers team page |

The deploy workflow still passes the latter three in case we decide to migrate those pages later.
Pull request builds pass only `QUEUEBOARD_REVIEWER_INTERESTS_API_URL`: they run the pull request's own code, so they are not given the Zulip key.

`SITE_URL` and `SITE_DOCS_URL` control where the build points and are described below.

`build.sh` unsets `GITHUB_TOKEN`, `MAP_ZULIP_EMAIL` and `MAP_ZULIP_KEY` when they are set but empty, which is what GitHub Actions passes for a secret or variable that has not been configured.
`make_site.py` tests whether they are present rather than whether they are usable, so without that an unconfigured pair would reach the Zulip API with an empty address and no credentials.

The map needs both halves because Zulip authenticates with the bot address as the basic-auth user and its key as the password. A mismatched pair is rejected exactly as a bad key is, with a 401, but the `zulip` client returns that error response as an ordinary dict rather than raising, so the scrape failed the whole build on `KeyError: 'members'` instead of emptying the map. That is why it is commented out rather than left to degrade; re-enabling it should check the response's `result` field.

`MAP_ZULIP_EMAIL` is a repository variable rather than a secret because a bot address is not sensitive, and it has no default in the code deliberately. The original site scrapes with `map-scraper-bot@leanprover.zulipchat.com`, whose key this repository does not hold, and hardcoding that address is precisely what turned an unrelated key into a failed deploy. Point it at whichever bot owns the key in `MAP_ZULIP_KEY`; Zulip shows an address and its key together under the bot in its settings.

The build process also reads four hardcoded Zulip custom profile field IDs, specific to the `leanprover` realm.
The fetch fails silently rather than loudly: a stale ID drops a user's website and GitHub links, and a stale coordinate field drops that user from the map entirely.
If the map ever comes back sparse or empty without an error, check those IDs first.

## Deployment

CI deploys to GitHub Pages on every push to `main`, and nightly, because the site embeds data fetched at build time which would go stale otherwise.
Pull requests trigger a build and upload the output as an artifact without deploying.

## Where the site is built for

`community/make_site.py` forms every internal link by appending to a base URL, so the whole site's location is one variable, `SITE_URL`, defaulting to `https://mathlib.org`.

The generated API documentation is a separate site and has its own variable, `SITE_DOCS_URL`, defaulting to `https://leanprover-community.github.io/mathlib4_docs/`.
It is used to form every declaration link on `100.html`, `1000.html`, `undergrad.html` and `mathlib-overview.html`.

`robots.txt` is the one file `make_site.py` does not produce: `build.sh` writes it directly, after the build.

## Known gaps

- **Google site verification.** `googlef0c00cb4d31b246f.html` verifies the other site and was not migrated; mathlib.org needs its own.
- **Front page wording is interim.** Its title, heading and opening paragraph are mathlib's, but the cards and "What is a proof assistant?" below them are still the community site's text, and it has no logo.
- **`theories.html` is not in the sidebar.** It is built and reachable, but only from `mathlib-overview.html` and `contribute/doc.html`; the sidebar lists the individual theory pages instead.
