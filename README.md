# UTM Parameter Form

A simple HTML form that captures and tracks UTM parameters for marketing campaigns.

## Features

- Captures UTM parameters from URL
- Responsive design
- Form validation
- UTM parameter testing interface

## Local Development

1. Clone the repository
2. Install dependencies:
   ```
   npm install
   ```
3. Start the local server:
   ```
   npm start
   ```
4. Open http://localhost:3000 in your browser

## Deployment to Render

1. Push your code to a GitHub repository
2. Go to [Render Dashboard](https://dashboard.render.com/)
3. Click "New" and select "Web Service"
4. Connect your GitHub repository
5. Configure the service:
   - Name: `windsurf-form` (or your preferred name)
   - Region: Choose the closest to your audience
   - Branch: `main` (or your default branch)
   - Build Command: `npm install`
   - Start Command: `npx serve -s`
6. Click "Create Web Service"

## Testing UTM Parameters

Test the form with UTM parameters by visiting:
`https://your-render-url.onrender.com/?utm_source=test&utm_medium=test&utm_campaign=test`

## License

MIT
