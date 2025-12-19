# gh-wrapped

A [GitHub CLI extension](https://docs.github.com/en/github-cli/github-cli/creating-github-cli-extensions) that generates a year-in-review summary of your GitHub activity, inspired by Spotify Wrapped. Get detailed stats on your contributions, activity patterns, top languages, and more—all as formatted markdown.

## Installation

Install this GitHub CLI extension using:

```bash
gh extension install joshbeckman/gh-wrapped
```

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) must be installed and authenticated
- `jq` for JSON parsing

## Usage

```bash
gh wrapped [year] [username]
```

### Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `year` | The year to generate stats for | Current year |
| `username` | GitHub username to analyze | Your authenticated username |

### Examples

```bash
# Generate stats for current year with your username
gh wrapped

# Generate stats for a specific year
gh wrapped 2024

# Generate stats for a specific user and year
gh wrapped 2024 octocat

# Create a gist with the output
gh wrapped 2024 | gh gist create -f wrapped-2024.md
```

## Output

The extension outputs markdown containing:

- **Contribution Summary** - Total contributions, commits, PRs, reviews, issues
- **Activity Patterns** - Busiest day of week, longest streak, peak activity day
- **Activity by Day of Week** - Visual bar chart of contributions per weekday
- **Monthly Breakdown** - Visual bar chart of contributions per month
- **Top Languages** - Languages you committed to most (public repos)
- **Top Repositories** - Repos you contributed to most (public repos)
- **Repositories Created** - New repos you created that year
- **Gists Created** - Gists you published that year
- **GitHub Sponsors** - Your sponsoring activity (self only)
- **Profile Stats** - Stars, followers, following counts

> [!NOTE]
> See an example at [this gist of my 20219 GitHub Wrapped](https://gist.github.com/joshbeckman/f6bdac657901e1fe3e862c8e4c0a7d98) generated with this script.

## Data Source

This tool uses GitHub's GraphQL API `contributionsCollection` endpoint, which provides the same data shown on your GitHub profile's contribution graph:

- Commits to default/gh-pages branches (not forks unless merged upstream)
- Opening issues and pull requests
- Reviewing pull requests
- Creating repositories

**Note:** Total contribution counts include both public and private repos. However, detailed breakdowns (languages, repositories) only show public repos since GitHub's API doesn't expose private repo details.

## License

MIT
