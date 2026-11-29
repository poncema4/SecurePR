# SecurePR Live Demo (about 3 minutes)

SecurePR runs inside GitHub Actions, so the demo has two parts: a quick local check, and the real gate results on GitHub. Part 3 is an optional live run.

## One-time setup (local part)

```powershell
cd SecurePR
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Part 1: local checks and benchmark (1 minute)

```powershell
python -m pytest -q
python scripts/accuracy_report.py
```

Expected: `61 passed`, then the benchmark from the 37 labeled cases: TP 15, FP 0, TN 16, FN 6, precision 1.0000, recall 0.7143, F1 0.8333.

Point out: precision is 100% (it never blocked a safe change), and the 6 false negatives are documented in the presentation and report.

## Part 2: the gate on real pull requests (2 minutes)

Open these in the browser:

1. **PASS:** PR #70 "demo: passing" (only adds README text): https://github.com/poncema4/SecurePR/pull/70, run #228 = success.
2. **BLOCK:** PR #71 "demo: blocking", first commit adds `password = "demo_password"` in `demo_security_test.py`.
   Run #229 = failure: https://github.com/poncema4/SecurePR/actions/runs/35016678949
   Open the run summary: 1 blocking finding, rule `securepr-python-hardcoded-credential`, overall result `BLOCK`.
3. **FIX, then PASS:** the second commit on the same PR removes the line.
   Run #230 = success: https://github.com/poncema4/SecurePR/actions/runs/35017489283

Point out: same pull request, BLOCK, fix, PASS. This is the lifecycle on slides 6 and 7.

## Part 3 (optional): run the gate live

Only if there are about 2 spare minutes; the gate takes about 1.5 minutes.

```powershell
git switch -c demo/live-block
Set-Content demo_live.py 'password = "classroom_demo_only"'
git add demo_live.py
git commit -m "demo: live block"
git push -u origin demo/live-block
gh pr create --title "demo: live block" --body "Classroom demo, will be closed."
```

Open the PR's Checks tab and wait for `SecurePR Security Gate`. It should fail with the hardcoded-credential finding. Afterwards close it without merging and delete the branch:

```powershell
gh pr close --delete-branch
git switch main
git branch -D demo/live-block
```

The value is a fake placeholder, never a real password.
