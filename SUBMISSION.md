# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**

My deploy.sh script first checks which version is currently running and saves it in the "previous" variable. If the same version is already running and healthy then it is skipping the deployment. Then, I copy the new version into a temporary directory and once copy is done it moves it into the "releases"folder. Then it switches the current symlink to the new version and restarts the application. 
After that, the script checks whether the application is healthy, if check fails, it reverts back to the previous version and restarts the application. Finally it removes the older releases and keeps the three newest ones, without deleting the version currently in use. 

Block 3 and Block 4 of my script prevents the half-copies release. First the script copies new version to temporary folder and once all files are copied we move that folder to the releases folder. Then in block 4 it switches the current symlink to point to the new release. This way the website prevents from using a version that is partially copied.


### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**

``` 
thapa@LAPTOP-3B7GEKI2:~/devops-lab-deploy-script$ ./deploy.sh v1.2.0
16:35:12 deploy v1.2.0 (previous: v1.1.0)
16:35:12 switching current -> v1.2.0
16:35:23 ERROR: v1.2.0 failed health check; rolling back
```

So when I deployed the broken version, the script switched to it and did the health check and it failed. When the check failed, the script switched the current symlink back to previous working version and restarted the application. Then I checked the health and confirmed.

```
16:35:23 ERROR: v1.2.0 failed health check; rolling back
thapa@LAPTOP-3B7GEKI2:~/devops-lab-deploy-script$ curl -i http://127.0.0.1:8090/healthz
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Thu, 03 Dec 2026 15:35:30 GMT
Content-Length: 33

{"status":"ok","version":"1.1.0"}
```

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**
thapa@LAPTOP-3B7GEKI2:~/devops-lab-deploy-script$ ./verify.sh
== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
Terminated                 setsid nohup python3 app.py > "$H/app.log" 2>&1
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

thapa@LAPTOP-3B7GEKI2:~/devops-lab-deploy-script$ ./verify-teardown.sh
PASS  /home/thapa/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3)
