See Github API for more information: [GitHub API](https://docs.github.com/en/rest/releases/releases?apiVersion=2022-11-28)

# GithubRelease

- `url`: const char*
- `assets_url`: const char*
- `upload_url`: const char*
- `html_url`: const char*
- `id`: int
- `node_id`: const char*
- `tag_name`: const char*
- `target_commitish`: const char*
- `name`: const char*
- `draft`: bool
- `prerelease`: bool
- `created_at`: const char*
- `published_at`: const char*
- `author`: std::vector\<[GithubAuthor](#githubauthor)\>
- `assets`: std::vector\<[GithubReleaseAsset](#githubreleaseasset)\>

# GithubReleaseAsset

- `url`: const char*
- `browser_download_url`: const char*
- `id`: int
- `node_id`: const char*
- `name`: const char*
- `label`: const char*
- `content_type`: const char*
- `state`: const char*
- `size`: int
- `download_count`: int
- `created_at`: const char*
- `updated_at`: const char*
- `author`: std::vector\<[GithubAuthor](#githubauthor)\>

# GithubAuthor

- `login`: const char*
- `id`: int
- `node_id`: const char*
- `avatar_url`: const char*
- `gravatar_id`: const char*
- `url`: const char*
- `html_url`: const char*
- `followers_url`: const char*
- `following_url`: const char*
- `gists_url`: const char*
- `starred_url`: const char*
- `subscriptions_url`: const char*
- `organizations_url`: const char*
- `repos_url`: const char*
- `events_url`: const char*
- `received_events_url`: const char*
- `type`: const char*
- `site_admin`: bool
