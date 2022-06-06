## To do next
- Finish Test App application
   - Calendar and shift editor (backend + frontend)
   - Sending automated emails on form submission and whatever else
   - Volunteer page still needs a lot of work (backend + frontend)
       - General page functionality, aesthetic/design
       - Need to add ability to change user's role
   - Form for recording some personal information (car type, etc)
   - Forms (viewing, submitting, editing, creating, etc)
      - There is some backend endpoints for form creation (making a new form) but they should be checked again
   - Setup auth property on HTTP requests for frontend to backend to indicate to add auth tokens.
   - Default auth middleware needs to be an Amplify auth checker
   - Finish home page
- Database still waiting to be implemented (probably Postgres)
   - [Prisma](https://www.prisma.io/) investigation
   - Connect to backend to DB
   - Create mock DB on frontend
   - Need to add CDK code to create/update SQL DB

## Other considerations
- Migrate off Amplify?
- E2E testing
- Backend integration testing
- Setup pipeline with AWS (codepipeline, codebuild, etc)
   - Setup staging? -- have a beta vs prod environment
- Separate website for docs (like thru docusaurus or something). Could be using GH pages
