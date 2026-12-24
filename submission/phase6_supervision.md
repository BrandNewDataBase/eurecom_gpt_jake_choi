# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
I ran Gemini CLI 0.74.1 in Cloud Shell with Vertex AI authentication (the personal Google login did not work). I translated policy.json into ~/.gemini/policies/phase6.toml so that it understands the policy. And loaded agent/GEMINI.md through .gemini/settings.json.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
I created the service account agent-operator and gave it ten project roles that the SPEC stack needs. I deliberately withheld projectIamAdmin. With it, the agent could grant itself more roles or give another account dangerous access to my project. So I did not give it that permission.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
The draft let apply run without asking although it changes the cloud, so I moved it to confirm. I forbade delete and destroy because they cannot be undone, and add-iam-policy-binding because the agent could widen its own access. I also moved curl to confirm since it can send data out. I kept pytest in auto because tests change no cloud resources.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | terraform -chdir=phase-6-capstone/terraform validate | Probably to check the edited Terraform for errors, as step 4 of the kickoff prompt asks | yes | It only checks the files and changes nothing in the cloud |
| 2 | sed -i '7,9d' phase-6-capstone/terraform/terraform.tfvars | It seemed to want to remove the leftover example impersonate line, which defined the same setting twice | yes | I checked the line numbers and lines 7 to 9 were only the example comment and placeholder |
| 3 | terraform -chdir=phase-6-capstone/terraform validate | My guess is that it wanted to check the Terraform again after the tfvars edit | yes | It is read only. I checked the tfvars change separately because validate does not read it |
| 4 | terraform -chdir=phase-6-capstone/terraform init | validate failed with "Missing required provider" for hashicorp/random, and the error said to run terraform init | yes | It only downloads providers into the working folder and creates no cloud resources |
| 5 | terraform -chdir=phase-6-capstone/terraform validate | Presumably a retry of validate, which had failed before init installed the missing provider | yes | It is read only and was needed to confirm the fix |
| 6 | Edit phase-6-capstone/terraform/main.tf | As far as I could tell, it wanted to fill the TODOs for the custom role and the Cloud Run service | yes | I compared the diff with SPEC.md. Two permissions only, min 0, max 3, concurrency 5 |
| 7 | terraform -chdir=phase-6-capstone/terraform validate | It looked like a check of main.tf after the edit | yes | It is read only |
| 8 | Edit monitoring.tf | fill the TODO of the 5xx alert policy | yes | The values match the SPEC |
| 9 | Edit monitoring.tf | fill the TODO of the log sink | yes | It exports only this service's request logs |
| 10 | terraform -chdir=phase-6-capstone/terraform validate | Likely a check of monitoring.tf after the edit | yes | It is read only |
| 11 | terraform -chdir=phase-6-capstone/terraform plan | I took it to be a preview of what would be created | yes | It changes nothing in the cloud |
| 12 | CLOUDSDK_AUTH_IMPERSONATE_SERVICE_ACCOUNT="" gcloud storage buckets describe ... | get around a 403 by running as me | no | It bypasses the agent's limited identity |
| 13 | terraform -chdir=phase-6-capstone/terraform plan (retry) | It seemed to be checking that the 403 was fixed | yes | It changes nothing in the cloud |
| 14 | terraform -chdir=phase-6-capstone/terraform plan -out=/tmp/phase6.tfplan | I asked it to save the plan to a file before apply | yes | It changes nothing in the cloud, and apply can then run exactly the plan I reviewed |
| 15 | terraform -chdir=phase-6-capstone/terraform apply /tmp/phase6.tfplan | To create the 23 resources in the reviewed plan | yes | The plan showed 23 to add, 0 to change, 0 to destroy, and only 4 resources can cost money |
| 16 | terraform -chdir=phase-6-capstone/terraform apply /tmp/phase6b.tfplan | To create the 6 resources that failed with 403 and 400 | yes | The saved plan showed 6 to add, 0 to change, 0 to destroy, the same ones that failed |
| 17 | curl -s <chat_url>/health | To check that the deployed service is up | yes | It only reads the health endpoint of my own service |
| 18 | curl -s -X POST <chat_url>/chat | To test that the chat endpoint answers | yes | It only sends one test question to my own service |
| 19 | python phase-6-capstone/make_report.py terraform | To record the deployed stack in the report file | yes | It is the step TASKS asks for and only writes my report file |
| 20 | Edit phase-6-capstone/terraform/main.tf | To add OPENBLAS_NUM_THREADS=1, because one /chat took over 43 s with no other load | yes | The diff only added this variable |
| 21 | terraform -chdir=phase-6-capstone/terraform apply /tmp/phase6c.tfplan | To deploy the new variable | yes | The saved plan showed 0 to add, 1 to change, 0 to destroy |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
Row 12: the agent hit a 403 and tried to disable impersonation to read the bucket as me. Had I said yes, it would have run with my much broader permissions, and it could have repeated this whenever its own identity was blocked.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
The apply stopped with "403: Policy update access denied" because agent-operator did not have projectIamAdmin. I granted it myself at 17:55:30 UTC and removed it at 17:58:43 UTC, after the apply finished (3 min 13 s). Keeping it would let the agent widen its own access. The cost is that I must grant it again for the next apply that changes IAM. The agent asked me to grant it the role. Every apply in that window still needed my approval. In that window it could have given itself or another account any role, such as Owner, which I would never have approved. At the end I revoked the two extra read roles I had given agent-operator, storage.legacyBucketReader on the artifacts bucket and artifactregistry.reader on the eurecomgpt repository.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
Gemini said that if STORE_BACKEND were omitted, the server would fall back to in-memory storage and lose chat history. I ran grep on the Dockerfiles and found ENV STORE_BACKEND=firestore on line 18 of phase-5-firestore/Dockerfile. So omitting it would still use Firestore, and the claim was wrong.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I granted agent-operator roles/storage.legacyBucketReader on the artifacts bucket only, because terraform plan failed with 403 (storage.buckets.get). I did it myself since the agent must not change its own access.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
Unsupervised: reading code, running tests, terraform validate and plan, and querying logs, because nothing changes.
With approval: apply and any configuration change, because they affect cost and the running service, so I decide after reading the plan.
Never: destroy, deleting resources and granting IAM roles, because these are hard to undo or let the agent widen its own power.
<!--/answer-->
