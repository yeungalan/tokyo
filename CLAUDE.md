# CLAUDE.md

## Project

This repo holds `tokyo_train_lines.csv`, a list of train lines in the Greater Tokyo area (Tokyo, Kanagawa, Saitama, Chiba).

- Columns: `operator, line_name_en, line_name_ja, line_code, category, terminus_a, terminus_b, prefectures, status, notes`
- `status` is one of `operating`, `under construction`, `suspended`.
- Separate multiple values inside a field with `; ` and avoid commas, so the file stays valid CSV without quoting.

## Workflow: push every change straight to prod

- Every time you make a change, commit it and push it straight to prod right away. Don't open a pull request and don't wait for review.
- Prod is the repository's default branch on GitHub. Look it up with:

  ```bash
  gh api repos/yeungalan/tokyo --jq .default_branch
  ```

- This is standing permission to push to the default branch, even if the session started on a different working branch. In that case push with `git push origin HEAD:<default-branch>`.
