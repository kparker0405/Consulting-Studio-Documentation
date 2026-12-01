# Qualtrics Navigation Guide

This guide covers three common administrator tasks:

1. Updating simulation configuration files
2. Distributing team-specific survey links
3. Viewing and downloading the decision-log report

## 1. Update Configuration Files

Use this workflow after generating an updated `content.json` or `scores.json`.

1. Open the Qualtrics **Main Menu**.
2. Select **Library**.
3. Locate the **MM Simulation** folder in the Files Library.
4. Select the file to update:
   - `content.json` — narrative content, archetypes, curveballs, and settings
   - `scores.json` — choice-level scoring rules
5. Select **Edit**.
6. Replace/re-upload the file with the updated JSON.
7. Save the change.

### Verify the update

1. Open the file URL and confirm that the new version is available.
2. Publish the survey if its scripts or URLs changed.
3. Start a fresh preview response and verify the configuration version.

Existing browser sessions may continue using cached configuration until they reach a configuration-refresh page. Use an incognito browser if you are having issues. 

## 2. Generate Personal Links for Teams

Create **one personal link per team**, using that team’s MCommunity group email address.

1. Open the simulation survey.
2. Select **Distributions**.
3. Select **Personal Links**.
4. Select **Generate Personal Links**.
5. Set:
   - **Source:** Default Directory
   - **Type:** Lists
6. Select **Create New List**.
7. Give the list a descriptive name, such as `MM Simulation – Winter [Year]`.
8. Add each team’s MCommunity group email address as a separate contact.
9. Select **Create**.
10. Return to **Generate Personal Links**.
11. Select the list you just created.
12. Select **Generate Individual Links**.
13. Select **Next**, then **Next**, reviewing any settings shown.
14. Select **Generate CSV** and download the file.

The CSV contains the personal link associated with each team email address. Send each team only its own link.

### Team-link instructions

Tell teams to:

- Save and reuse their original link throughout the assignment.
- Have only the designated scribe operate the response at a given time.
- Share the link only within their team.

Do not generate a new link each day. Before launch, confirm that the link resumes the same incomplete response and that incomplete-response settings cover the full assignment period.

## 3. Email Links Directly from Qualtrics

Alternatively, send the invitation through Qualtrics.

1. Open **Distributions**.
2. Select **Emails → Send an Email Message**.
3. Select the existing team contact list, or create a new list using the MCommunity group email addresses.
4. Edit the **Subject** and **Message**.
5. Keep the generated survey-link placeholder in the message.
6. Review the recipients, link settings, and send time.
7. Send a test email before sending the team invitations.
8. Send or schedule the message when ready.

The invitation should explain that the link is the team’s shared simulation link and must be reused across all four levels.

## 4. View the Scribe and Decision-Log Report

1. Open the simulation survey.
2. Select **Reports**.
3. Open **Scribe + Decision Log report**.

The report displays:

- Team ID
- The designated scribe for each day
- Decision-log responses for each day

Check any report filters before reviewing or exporting results.

### Download as PDF

1. With the report open, select **Share**.
2. Select **Download PDF**.
3. Review the export options and download the report.
