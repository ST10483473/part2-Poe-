/Controllers
   ClaimsController.cs
   HomeController.cs

/Models
   Claim.cs

/Views
   /Claims
      Submit.cshtml
      Status.cshtml
      Dashboard.cshtml (optional, can also be in Shared)
   /Home
      Index.cshtml
      Privacy.cshtml
   /Shared
      _Layout.cshtml
      (Dashboard.cshtml if you prefer Shared)

/wwwroot/css
   site.css
( How To use website)  

Home Page

Shows profile info and quick navigation buttons.

Use it as a landing page to jump to Dashboard, Submit, or Status.

Dashboard

Central hub for managing claims.

Search claims by lecturer name.

Filter claims by status.

Approve, Reject, or Delete claims directly from the table.

Submit Page

Enter claim details (lecturer name, hours worked, hourly rate, notes, file path).

Submit to add the claim to the system.

Redirects back to Dashboard.

Status Page

View the current state of all claims.

Track whether they are Pending, Approved, or Rejected.

Privacy Policy

Outlines generic policies for data handling.

Confirms that your information is secure and only used for claim processing.
