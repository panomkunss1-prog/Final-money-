# Runtime Evidence — iPhone Web Final

Implemented:
- Mobile-first web app
- HTTPS-host-ready architecture
- Server-side Gemini proxy at `/api/analyze`
- Server-side health endpoint
- API key is read from server environment, not browser
- Receipt image upload -> Gemini -> Review -> Confirm -> local save

NOT EXECUTED here:
- Actual Vercel deployment
- iPhone Safari runtime
- Gemini request using user's secret key
- Real receipt accuracy

Reason: deployment credentials and user's secret key are not available to this build environment.
