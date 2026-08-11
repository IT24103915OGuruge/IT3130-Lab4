# GitHub Version Control Lab - Part 1

## Files
- `profile-page.html` - Profile page created for the feature branch.
- `style.css` - Styling for the profile page.

## Git Commands / Answers

Replace `<repository-url>` and `<student-id>` with your own details.

### 1. Create a public GitHub repository
Create a new **public** repository on GitHub.

### 2. Clone the repository
```bash
git clone <repository-url>
cd <repository-folder>
```

### 3. Create and switch to the feature branch
```bash
git switch -c feature/<student-id>/profile-page
```

Example:
```bash
git switch -c feature/12345/profile-page
```

### 4. Add the files
Copy `profile-page.html` and `style.css` into the cloned repository.

### 5. Inspect, stage, commit and push
```bash
git status
git add .
git commit -m "Add profile page structure"
git push -u origin feature/<student-id>/profile-page
```

### 6. Verify on GitHub
Open the GitHub repository and check that the feature branch and the new files are visible.

### 7. Create the Pull Request
On GitHub:
1. Open the **Pull requests** tab.
2. Click **New pull request**.
3. Set the base branch to `main`.
4. Set the compare branch to `feature/<student-id>/profile-page`.
5. Title: `Add profile page`
6. Description: `Added a simple profile page using HTML and CSS. The files were checked by opening the HTML page in a browser.`

### 8. Review and merge
Review the changed files, click **Merge pull request**, confirm the merge, and delete the remote feature branch.

### 9. Return to local main and update
```bash
git switch main
git pull origin main
git status
```

The final `git status` should show a clean working tree, for example:
`nothing to commit, working tree clean`
