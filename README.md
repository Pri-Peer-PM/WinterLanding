# Winter Landing Page

A landing page inspired by winter.inc with lead capture functionality and Supabase integration.

## Features

- Responsive, dark-themed landing page
- Lead magnet form with Name and Email validation
- PDF download upon successful form submission
- Supabase integration for lead storage
- Admin modal to view captured leads
- Supabase Row Level Security (RLS) configured

## Branches

- **`dev`** - Local development (includes PDF and brand image, runs on localhost:8080)
- **`stage`** - Staging environment (clean codebase, deployed to Vercel preview)
- **`production`** - Production environment (clean codebase, deployed to Vercel production)
- **`main`** - GitHub default branch (tracks production)

## Installation

### Option 1: Clone and Run Locally

```bash
# Clone the repository
git clone https://github.com/Pri-Peer-PM/WinterLanding.git
cd WinterLanding

# Switch to local branch for full assets (optional)
git checkout local

# Start a local server
python3 -m http.server 8080

# Open in browser
# Visit http://localhost:8080
```

### Option 2: Using Node.js

```bash
# Install http-server globally
npm install -g http-server

# Clone and run
git clone https://github.com/Pri-Peer-PM/WinterLanding.git
cd WinterLanding
http-server -p 8080
```

## Supabase Setup

1. Create a Supabase project at [supabase.com](https://supabase.com)
2. Run the following SQL in your Supabase SQL Editor:

```sql
-- Create leads table
CREATE TABLE leads (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_leads_email ON leads(email);
CREATE INDEX idx_leads_created_at ON leads(created_at DESC);

-- Grant permissions
GRANT INSERT ON public.leads TO anon;
GRANT SELECT ON public.leads TO anon;
GRANT USAGE, SELECT ON SEQUENCE public.leads_id_seq TO anon;

-- Enable RLS
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "anon_insert" ON leads
  FOR INSERT
  TO anon
  WITH CHECK (true);

CREATE POLICY "service_role_select" ON leads
  FOR SELECT
  TO service_role
  USING (true);
```

3. Get your project URL and anon key from Supabase Settings → API
4. Update the Supabase credentials in `index.html`:

```javascript
const SUPABASE_URL = 'YOUR_PROJECT_URL';
const SUPABASE_KEY = 'YOUR_ANON_KEY';
```

## Usage

### For Users

1. Click the "Get the Guide" button (bottom-right corner)
2. Enter your name and email
3. Click "Send me the guide"
4. The PDF will download automatically after successful submission

### For Admins

1. Click "Admin" in the top navigation
2. View all captured leads in the table
3. Click "Refresh" to load the latest data

## Customization

### Replace the PDF

1. Place your PDF in the project directory
2. Update the filename in `index.html`:
```javascript
link.href = 'your-file.pdf';
link.download = 'your-file.pdf';
```

### Replace the Brand Image

1. Place your image in the project directory
2. Update the HTML:
```html
<img src="your-image.png" alt="Brand" class="brand-img">
```

### Update Supabase Credentials

Edit the Supabase configuration in `index.html`:
```javascript
const SUPABASE_URL = 'https://your-project.supabase.co';
const SUPABASE_KEY = 'your-anon-key';
```

## License

MIT
