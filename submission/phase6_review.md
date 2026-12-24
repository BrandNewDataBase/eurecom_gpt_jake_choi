# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
google_cloud_run_v2_service.chat, line 125
<!--/answer-->

<!--answer:fault_a_what-->
min_instance_count = 1 keeps one instance running even with no requests. SPEC requires min 0 and says nothing may run while idle, so this would cost money all the time.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
min_instance_count = 0
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
google_project_iam_member.chat_roles, line 69
<!--/answer-->

<!--answer:fault_b_what-->
roles/bigquery.dataViewer on the whole project lets the service account do more than the server needs across all datasets. SPEC requires a custom role with only two table permissions instead of a broad viewer role.
<!--/answer-->

<!--answer:fault_b_fix-->
Remove "roles/bigquery.dataViewer" from chat_roles and add

```hcl
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "chatBigQueryReader"
  title       = "Chat BigQuery Reader"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
google_logging_project_sink.requests_to_bq, line 196
<!--/answer-->

<!--answer:fault_c_what-->
The sink has no unique writer identity setting and no permission to write to the dataset. Apply succeeds but the request logs never reach BigQuery.
<!--/answer-->

<!--answer:fault_c_fix-->
Add unique_writer_identity = true inside the sink and add

```hcl
resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
I would approve after these three fixes. The hardest fault to notice after apply is B, because the service works normally and shows no error. I would find it by listing the service account's roles in the project IAM policy. The log sink fault would show up when a query of the log table returns nothing.
<!--/answer-->
