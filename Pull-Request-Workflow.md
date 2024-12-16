# Pull Request Workflow

This page explains how to handle PBIP files using Git and Pull Requests.

## Step 1: Add PBIP Files
1. Open Power BI Desktop and export the PBIP files:
   - Go to **File > Export > Power BI Project (Preview)**.
2. Add the exported PBIP files to the repository folder.

## Step 2: Create a Feature Branch
1. Create a new branch:
   ```bash
   git checkout -b feature/add-visuals
2.Make changes to the PBIP files using Power BI Desktop.
bash -
git add .
git commit -m "Added new visuals to PBIP files"
git push origin feature/add-visuals

