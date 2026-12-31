# Karpagam College – Student Check-in

A static page that sends a student's first name and dream destination to Salesforce
as a Lead, using Web-to-Lead. No server, database or API keys.

## Files

| File | Purpose |
|---|---|
| `index.html` | Check-in form |
| `thank-you.html` | Page Salesforce returns the student to |
| `style.css` | Styling for both pages |

## Form fields

| Form field | Salesforce | Shown to student |
|---|---|---|
| `last_name` | Lead Last Name (appears as Name) | Yes, labelled "Your first name" |
| `00NQy00002DszZ3` | Lead `Dream_Destination__c` | Yes |
| `description` | Lead Description | Only when "Other" is chosen |
| `company` = `Karpagam` | Lead Company | No |
| `oid` | Salesforce Organization ID | No |
| `retURL` | Address of `thank-you.html`, set when the page loads | No |

The Organization ID and field ID are visible in the page source. That is normal for
Web-to-Lead; they are identifiers, not credentials.

## Things to know

- Serve the pages over `https://`. Opening `index.html` from disk does not give
  Salesforce a usable return address.
- The thank-you page means Salesforce received the form, not that the Lead was
  definitely saved. Check the Leads in Salesforce.
- Salesforce accepts about 500 web leads per 24 hours.
- The form is public and has no reCAPTCHA. After the event, turn off Web-to-Lead in
  Setup or take the page down.

## Publish with GitHub Pages

Upload only the contents of this folder, so that `index.html` is at the top of the repository.

1. On GitHub, create a **public** repository named `salesforce`.
2. Choose **Add file > Upload files**, add `index.html`, `style.css`, `thank-you.html` and `README.md`, then commit to `main`.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Wait a few minutes, then open the address shown on that page. Students do not need to log in.

## Public URL

https://r-brindha26.github.io/salesforce/
