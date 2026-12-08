# Publish TIME REAPER as a public project and Python package

There are two different kinds of "global" publishing:

- **GitHub** makes the source code publicly viewable and forkable.
- **PyPI** makes the package installable with `python -m pip install ...` by Python users around the world.

Publishing to either service is a separate action. This ZIP does not publish anything automatically.

## Part A — Put the project on public GitHub

1. Sign in to GitHub in your browser.
2. Create a new repository named `TIME-REAPER`.
3. Set visibility to **Public**. A public repository can be viewed by anyone.
4. Do not create an extra README or license if you are uploading this project's existing files; the ZIP already contains them.
5. Extract this ZIP on your computer. Open the extracted `TIME-REAPER-ULTIMATE` folder.
6. In the GitHub repository, choose **Add file → Upload files**.
7. Upload the contents of the extracted folder (including `src`, `.github`, `tests`, `windows`, and `termux`). Do not upload the outer ZIP as the only file.
8. Enter a commit message such as `Publish TIME REAPER v3.0.0` and commit the upload.
9. Open the repository page and check that `README.md`, `pyproject.toml`, and `src/time_reaper/cli.py` are visible.

Tip: the GitHub browser upload accepts up to 100 files at once and has a per-file size limit. This project is small. Follow the current GitHub upload instructions if the interface changes.

## Part B — Publish the installable command on PyPI

The package is configured with the distribution name `time-reaper-braneeth`. The name might already be taken; PyPI package names are unique. Check the project name on PyPI before you publish. If taken, change `name` in `pyproject.toml` and the install command in `README.md` to a name you own and that is available.

### Easier and safer route: GitHub Actions Trusted Publishing

A workflow is included at `.github/workflows/publish.yml`.

1. Create/sign in to your PyPI account.
2. In PyPI account settings, open **Publishing** / **Add a new pending publisher**.
3. Choose GitHub Actions and enter:
   - PyPI project name: `time-reaper-braneeth` (or your final available package name)
   - GitHub owner: your exact GitHub username
   - Repository: `TIME-REAPER`
   - Workflow filename: `publish.yml`
   - Environment: `pypi`
4. In GitHub, open the repository's **Settings → Environments**, create an environment named `pypi`, and consider requiring a manual reviewer before publication.
5. In the repository, create a Release and tag it `v3.0.0`.
6. Publish the Release. GitHub Actions should build the package and request permission to publish it to PyPI through Trusted Publishing.
7. Check the Actions tab for a green/successful workflow, then check the PyPI project page.

Do not put a PyPI password or API token in source code or commit it to GitHub. Trusted Publishing avoids storing a long-lived token in the repository. The exact setup screens can change; follow the official PyPI Trusted Publishing guide linked below.

### Manual alternative (from a computer)

From the extracted project folder:

```bash
py -m pip install --upgrade build twine
py -m build
py -m twine check dist/*
py -m twine upload dist/*
```

Use `python` instead of `py` on Termux/macOS/Linux. Twine will ask for your PyPI credentials/token. Never paste a token into a public chat, README, source file, or GitHub commit.

## Part C — How people install it after it is published

Android Termux:

```bash
pkg install python
python -m pip install time-reaper-braneeth
reaper
```

Windows PowerShell:

```powershell
py -m pip install time-reaper-braneeth
reaper
```

If the `reaper` command is not on PATH, run `python -m time_reaper` (Windows: `py -m time_reaper`) or fix the Python Scripts directory PATH.

## Official guides

- Python packaging tutorial: https://packaging.python.org/en/latest/tutorials/packaging-projects/
- PyPI publishing: https://docs.pypi.org/publishing/publishing-to-pypi/
- PyPI Trusted Publishers: https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/
- GitHub upload files: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
