Client Application
        |
        |
Authentication Layer
        |
        |
Identity Provider
        |
        |
Session Manager
        |
        |
Authorization Middleware
        |
        |
Protected ResourcesUser
 |
OAuth Provider
 |
Callback Handler
 |
Create Session
 |
Access Workspaceinterface Session {
  id: string;
  userId: string;
  workspaceId: string;
  expiresAt: Date;
  createdAt: Date;
}Role Owner
 |
Admin
 |
Manager
 |
Member
 |
Viewer{
  workspace:create: true,
  project:edit: true,
  billing:view: false,
  users:manage: true
}User
 |
Organization
 |
Workspace
 |
Resources{
 userId,
 organizationId,
 workspaceId
}export async function middleware(request) {

 const session = await getSession();

 if (!session) {
   return redirect("/login");
 }

 return next();

}Authorization: Bearer ACCESS_TOKENGET /api/projects

Authorization: Bearer token_hereusers
-----
id
email
name
created_at


sessions
--------
id
user_id
token
expires_at


organizations
--------------
id
name
owner_id


memberships
------------
user_id
organization_id
roleUser creates account
        |
Validate input
        |
Create user record
        |
Send verification
        |
Create session
        |
Redirect dashboardCredentials submitted
        |
Validate identity
        |
Generate session
        |
Load workspace
        |
Grant permissions