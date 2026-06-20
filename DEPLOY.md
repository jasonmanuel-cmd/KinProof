# Deploy KinProof to GitHub

The local repository is already initialized and committed.

Remote:

```bash
git remote -v
```

Expected remote:

```bash
origin https://github.com/jasonmanuel-cmd/KinProof.git
```

## Push with GitHub CLI

```bash
gh auth login
git push -u origin main
```

## Push with a GitHub Personal Access Token

Create a fine-grained token at GitHub with access to the `KinProof` repository and permission for **Contents: Read and write**. Then run:

```bash
git push -u origin main
```

When Git asks for credentials:

- Username: your GitHub username
- Password: paste the token, not your GitHub password

## Push with SSH instead

```bash
git remote set-url origin git@github.com:jasonmanuel-cmd/KinProof.git
git push -u origin main
```

## Turn on GitHub Pages

After pushing:

1. Open `https://github.com/jasonmanuel-cmd/KinProof`
2. Go to **Settings** → **Pages**
3. Source: **Deploy from a branch**
4. Branch: `main`
5. Folder: `/root`
6. Save

Your site should publish at something like:

```txt
https://jasonmanuel-cmd.github.io/KinProof/
```
