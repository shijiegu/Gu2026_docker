# Publishing the article to the HHMI workspace

The article in [`article/`](article/) is published to the HHMI workspace ([workspace.hhmi.org](https://workspace.hhmi.org)) with Curvenote. Its settings are in [`article/curvenote.yml`](article/curvenote.yml) and its first page is [`article/index.md`](article/index.md). The Docker files at the root of the repository are not affected.

## How it works

- `main` is your working branch. Nothing on `main` is published.
- `publish` is what goes to the HHMI workspace.
- To preview: open a pull request from your branch (or from `main`) into `publish`. GitHub Actions builds a draft and comments a preview link on the pull request. Each new push to the pull request updates the preview.
- To submit: merge the pull request into `publish`. GitHub Actions submits the article to the venue, where the venue's editors can review and publish it.

The workflows are in [`.github/workflows/draft.yml`](.github/workflows/draft.yml) (preview) and [`.github/workflows/submit.yml`](.github/workflows/submit.yml) (submit).

> [!IMPORTANT]
> The venue is set to `frank-lab` in the `VENUE:` line at the top of both workflow files. Confirm with Curvenote that this is the right venue for this article, and change both lines if not.

## One-time setup (repository admin)

1. **Create the `publish` branch**, if it doesn't exist yet. On GitHub, open the branch menu, type `publish` and choose "Create branch publish from main", or run:

   ```shell
   git push origin main:publish
   ```

2. **Create a Curvenote API token.** Sign in at [workspace.hhmi.org](https://workspace.hhmi.org), open your account menu, go to **Settings › API tokens** and choose **Create token** (see [API tokens](https://curvenote.com/docs/scms/account/api-tokens)). Name it after this repository and copy it straight away: it is shown only once. The token acts as you, so your account must be allowed to submit to the venue; if it isn't, ask Curvenote or the venue admin to add you to the venue's team.

3. **Add the token to the repository** as an Actions secret named `CURVENOTE_TOKEN`: on GitHub, go to **Settings › Secrets and variables › Actions › New repository secret**. Or run:

   ```shell
   gh secret set CURVENOTE_TOKEN -R shijiegu/Gu2026_docker
   ```

4. **Make sure GitHub Actions is enabled** under **Settings › Actions › General**. Actions are off by default on forks. The workflows ask for the permissions they need (including `pull-requests: write` to comment the preview link), so nothing else needs changing there.

Tokens expire (90 days by default). When the token expires, previews and submissions fail with an authentication error: create a new token and update the `CURVENOTE_TOKEN` secret.

More detail: [Curvenote GitHub Actions](https://curvenote.com/docs/cli/automation/github-actions).

## Preview locally

Install the [Curvenote CLI](https://curvenote.com/docs/cli), then:

```shell
cd article
CURVENOTE_FIGURE=1 curvenote start
```

and open the local link it prints. `CURVENOTE_FIGURE=1` turns on Curvenote's figure features, as in the workflows.

## Add pages and figures

- Add a page: create a new `.md` file in `article/` and list it under `toc:` in `article/curvenote.yml`.
- Add figures: put image files in `article/` (for example in `article/figures/`) and reference them from your pages. See [Curvenote figures](https://curvenote.com/docs/cli/figures) for the figure syntax.
