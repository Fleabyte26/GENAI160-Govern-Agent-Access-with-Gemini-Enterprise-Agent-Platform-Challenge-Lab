# GENAI160 - Deploy a BigQuery agent to Agent Runtime with Agent Identity (Challenge Lab)

Pass mark is 80%. Three checkpoints: Task 2 (40 points), Task 3 (40 points), Task 4 (20 points). Tasks 2 and 3 alone reach the pass mark.

Where things go: every command block is pasted in the Cloud Shell terminal (the black window at the bottom of the console). The only things typed in the agent's Playground are the plain-English questions, like "What is the schema of the invoice table?".

## Known lab traps/bugs (read first)

1. The agent name, staging bucket, model ID and region are different in every lab instance. Copy them from your own lab page, never from a video or a friend.
2. Wrong region = the deploy succeeds but the Task 2 check scores 0. Use the REGION shown in Task 2 of your lab page.
3. Task 1 writes `GOOGLE_CLOUD_LOCATION=global` in the .env file. That is correct, leave it. The REGION value is only for deploy.py.
4. The deploy takes 5-10 minutes. Do not close Cloud Shell and do not run deploy.py twice. A second run creates a second agent with a different ID, and then the role grant can land on the wrong one.
5. In IAM, do NOT edit the existing `principalSet://...` row. The roles must be bound to your agent's own `principal://...` identity. The block in Task 3 does this for you.
6. After granting roles, the agent can still answer "Access Denied" for 1-2 minutes. Wait, start a new Playground session, ask again.
7. deploy.py prints an EXPERIMENTAL UserWarning at the start and CloudLoggingHandler / "Failed to send pending logs" lines at the end. Both are harmless.
8. deploy.py as downloaded crashes with `NameError: name 'PROJECT_ID' is not defined` until the placeholders are filled in (Task 2 block).
9. The checker lags. If a check fails, wait 30-60 seconds and click again.
10. Trust the countdown on your lab page, not the advertised duration.

## Task 1. Environment

1. Console: Gemini Platform > Agents > Enable APIs > Enable. (The console used to call this Agent Platform. Same place.)
2. Open Cloud Shell and use the lab's own three copy buttons in Task 1, in order (download, install, .env file). They are already filled with your instance values, so do not retype them.

Confirm the download worked before going on:

```bash
ls ~/bigquery_agent_installer/deploy.py ~/bigquery_agent_installer/bigquery_agent/.env
```

Both paths must print with no error. If you see "No such file or directory", the lab's copy buttons were skipped or failed. Run them again; nothing below works without that folder.

Then edit the three quoted values below (all three are listed in Task 2 of your lab page) and paste:

```bash
echo "PASTE_AGENT_NAME" > ~/agentname
echo "PASTE_AGENT_BUCKET_NAME" > ~/staging
echo "PASTE_REGION" > ~/region
```

Paste as is (everything here is detected):

```bash
cd ~/bigquery_agent_installer
gcloud config get-value project > ~/project
gcloud projects describe `cat ~/project` --format="value(projectNumber)" > ~/projnum
grep '^MODEL=' bigquery_agent/.env | cut -d= -f2 > ~/model
head ~/project ~/projnum ~/model ~/agentname ~/staging ~/region
```

You should see six values, none empty and none still starting with PASTE. The model must match MODEL_VERSION on your lab page.

## Task 2. Deploy with Agent Identity

The placeholders in deploy.py are bare words used inline (PROJECT_ID, REGION, AGENT_NAME, MODEL_VERSION, IDENTITY_TYPE) plus one quoted "STAGING_BUCKET_NAME". Running the file untouched fails with `NameError: name 'PROJECT_ID' is not defined`. Fill them in:

```bash
cd ~/bigquery_agent_installer
cp deploy.py deploy.py.bak
sed -i "s|\"GOOGLE_CLOUD_PROJECT\", PROJECT_ID)|\"GOOGLE_CLOUD_PROJECT\", \"`cat ~/project`\")|" deploy.py
sed -i "s|\"GOOGLE_CLOUD_REGION\", REGION)|\"GOOGLE_CLOUD_REGION\", \"`cat ~/region`\")|" deploy.py
sed -i "s|\"DISPLAY_NAME\", AGENT_NAME)|\"DISPLAY_NAME\", \"`cat ~/agentname`\")|" deploy.py
sed -i "s|\"STAGING_BUCKET_NAME\"|\"`cat ~/staging`\"|" deploy.py
sed -i "s|\"identity_type\": IDENTITY_TYPE,|\"identity_type\": types.IdentityType.AGENT_IDENTITY,|" deploy.py
sed -i "s|\"MODEL\", MODEL_VERSION)|\"MODEL\", \"`cat ~/model`\")|" deploy.py
grep -n -E "GOOGLE_CLOUD_PROJECT\",|GOOGLE_CLOUD_REGION\",|DISPLAY_NAME\",|^STAGING_BUCKET|identity_type|\"MODEL\"," deploy.py
```

You should see six lines carrying your real project, region, agent name, gs:// bucket, `types.IdentityType.AGENT_IDENTITY` and model. If any still shows a capital-letter placeholder, type that value by hand in the Cloud Shell Editor. To start over: `cp deploy.py.bak deploy.py`.

Deploy (5-10 minutes, run once):

```bash
cd ~/bigquery_agent_installer
python3 deploy.py
```

Wait for "Agent deployed successfully!".

Check my progress: Deploy an Agent with Agent Identity to Agent Runtime

## Task 3. Grant permissions

First do what the lab asks. Open the agent's Playground:

1. In the console, go to Gemini Platform > Agents > Deployments. (Search "Deployments" in the top search bar if you cannot find it. Older screens say Agent Platform.)
2. Click your agent's name in the list (the Agent name from your lab page).
3. The agent opens on its Dashboard. In the LEFT menu, click Playground.
4. Paste this prompt and send it:

```text
What is the schema of the invoice table?
```

The lab says this fails with Access Denied. In a real run the agent answered with the schema anyway. Either result is fine, the checkpoint only looks at the roles.

Now go back to the Cloud Shell terminal (the black window at the bottom of the console, where deploy.py ran). Blocks A and B are pasted there, NOT in the Playground. The Playground is only for the typed prompts.

Block A - paste in Cloud Shell. It reads the agent's identity from the API:

```bash
printf 'https://%s-aiplatform.googleapis.com/v1beta1/projects/%s/locations/%s/reasoningEngines' `cat ~/region` `cat ~/project` `cat ~/region` > ~/url
curl -s -H "Authorization: Bearer `gcloud auth print-access-token`" `cat ~/url` > ~/engines.json
grep -o '"effectiveIdentity": *"[^"]*"' ~/engines.json | cut -d'"' -f4 | sed 's|^principal://||' > ~/agentid
cat ~/agentid
test `wc -l < ~/agentid` -eq 1 && grep -q '^agents\.global\..*reasoningEngines/' ~/agentid && echo IDENTITY_OK
```

You should see one line starting with `agents.global.org-` and ending with `/reasoningEngines/` plus the same number deploy.py printed, then IDENTITY_OK. If IDENTITY_OK is missing, go to "Only if Block A failed" at the end of this task.

Block B - paste in Cloud Shell, same terminal. It grants the two roles (it refuses to run without a valid identity):

```bash
grep -q 'reasoningEngines/' ~/agentid && gcloud projects add-iam-policy-binding `cat ~/project` --member="principal://`cat ~/agentid`" --role="roles/bigquery.dataEditor" --condition=None --quiet > /dev/null
grep -q 'reasoningEngines/' ~/agentid && gcloud projects add-iam-policy-binding `cat ~/project` --member="principal://`cat ~/agentid`" --role="roles/bigquery.user" --condition=None --quiet > /dev/null
gcloud projects get-iam-policy `cat ~/project` --flatten="bindings[].members" --filter="bindings.members:reasoningEngines" --format="table(bindings.role,bindings.members)"
```

You should see "Updated IAM policy" twice, then two entries, `roles/bigquery.dataEditor` and `roles/bigquery.user`, both on your `principal://` identity.

Check my progress: Grant permissions to Agent

### Only if Block A failed

Skip this section if you saw IDENTITY_OK. Pasting it unedited wipes the good value.

On the agent's Dashboard (Gemini Platform > Agents > Deployments > your agent's name) click Copy identity (top right), replace PASTE_IDENTITY_HERE with the copied value, keep the quote marks, paste in Cloud Shell, then run Block B again:

```bash
echo "PASTE_IDENTITY_HERE" | sed 's|^principal://||' > ~/agentid
cat ~/agentid
```

## Task 4. Talk to the agent

Wait 1-2 minutes after the grant. Go back to the same Playground (Gemini Platform > Agents > Deployments > your agent's name > Playground in the left menu). Click New Session, then send these three prompts, one at a time, waiting for each answer:

```text
What was the total sum of the invoice totals that arrived in April 2026? What invoices are not paid?
```

```text
What is the total number of unpaid invoices we currently have?
```

```text
What is the schema of the invoice table?
```

Expected: a total of 7672.85 for April, 6 unpaid invoices, and a 6-column schema (invoice_date, date_processed, invoice_id, vendor_name, invoice_total, payment_status). If you still get Access Denied, wait another minute and resend in a new session.

Check my progress: Communicate with your Agent through the Playground
