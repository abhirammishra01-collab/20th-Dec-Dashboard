# DSA 360 – Business Command Center

Deployable static demo dashboard with fictional January 2027 business data.
No dependencies, build, API keys or environment variables are required.

## Deploy on Vercel (Git import)

1. Extract this ZIP into a new project directory. The root must contain vercel.json and public/.
2. Push the extracted project to a Git repository (GitHub, GitLab or Bitbucket).
3. In Vercel, select Add New / Project and import that repository.
4. Use Framework Preset: Other. Root Directory: the directory containing vercel.json.
5. Build Command: empty (Override enabled). Output Directory: public.
6. Deploy. Open the deployment URL.

## Deploy from the command line

If Node.js is available, open a terminal in the extracted project directory:

    npx vercel

Follow the Vercel login and project-link prompts. To deploy to production:

    npx vercel --prod

## Project layout

- public/index.html: dashboard template
- public/style.css: responsive interface
- public/app.js: filterable dashboard, KPI logic, drill-downs, CSV exports
- public/data.json: synthetic January 2027 dataset
- vercel.json: deployment configuration

## Verification after deployment

Open the site and check January 2027 / All executives. Expected values:
- Loan disbursement: INR 7,800,000
- Eligible commission revenue: INR 165,000
- Operating expenses: INR 92,000
- Management operating result: INR 73,000
- Leads: 165; disbursed loan cases: 32

Try a weekly date filter and an executive filter, select a metric to view records,
and export a CSV report.

## Data and production limitations

This version is a static analytics prototype, not an authenticated operational
system. All records are synthetic. Targets and allocation assumptions are
saved only in the current browser. The data.json file is a static web asset,
accessible to authorised visitors of the deployment. Do not replace it with
real customer data or confidential business records until a secure backend,
authentication, role permissions and protected storage are implemented.
Vercel deployment access depends on your project configuration.
