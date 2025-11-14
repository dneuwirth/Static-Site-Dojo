# Static Site Dojo - Implementation Steps

## Step-by-Step Guide

### 1. Initialize Node.js Project and Install 11ty
- Create `package.json` with npm init
- Install Eleventy as a dev dependency
- Add build scripts to package.json

### 2. Configure 11ty
- Create `.eleventy.js` configuration file
- Set input/output directories
- Configure passthrough copy for CSS assets
- Enable HTML Base plugin for GitHub Pages support

### 3. Convert Templates to 11ty Format
- Move `layout.html` to `_includes` directory
- Add front matter to `index.html` to use the layout
- Add front matter to `training.html` for pagination setup
- Update layout.html to render page content properly

### 4. Set Up Pagination for Training Pages
- Configure pagination in `training.html` front matter
- Generate individual pages for each training course
- Set up proper permalinks structure (`/trainings/[id]/`)

### 5. Create GitHub Actions Workflow
- Create `.github/workflows/` directory
- Add workflow YAML file for 11ty build and deployment
- Configure GitHub Pages deployment
- Set up proper permissions and branches

### 6. Test and Deploy
- Build the site locally to verify
- Commit and push changes to GitHub
- Enable GitHub Pages in repository settings
- Verify deployment is successful
