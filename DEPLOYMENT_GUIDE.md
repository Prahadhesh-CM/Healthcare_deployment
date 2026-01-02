# Hcare Deployment Guide for InfinityFree

This guide will help you deploy your **React Frontend** and **PHP Backend** to InfinityFree.

## Prerequisites
1.  Register for an account at [InfinityFree](https://www.infinityfree.com/).
2.  Create a "Hosting Account" (this gives you your domain, e.g., `yoursite.rf.gd`).
3.  Download and install [FileZilla Client](https://filezilla-project.org/) (for uploading files).

---

## Part 1: Database Setup
1.  **Export Local Database**:
    *   Open phpMyAdmin on your local computer (`http://localhost/phpmyadmin`).
    *   Select your database (`hcare_db`).
    *   Click "Export" > "Quick" > "Go". Save the `.sql` file.

2.  **Create Remote Database**:
    *   Log in to InfinityFree Client Area.
    *   Go to **Control Panel** (Vue Panel).
    *   Click on **MySQL Databases**.
    *   Create a new database (e.g., `if0_345678_hcare`).
    *   **Note down** the "MySQL Host Name", "MySQL User Name", and "MySQL Password" (found in Client Area).

3.  **Import Database**:
    *   In the Control Panel, click **phpMyAdmin**.
    *   Click "Connect Now" (or login with the credentials if asked).
    *   Select your new database on the left.
    *   Click "Import" > "Choose File" (select your local `.sql` file) > "Go".

---

## Part 2: Backend Deployment (PHP)

1.  **Prepare Files**:
    *   Navigate to your local backend folder: `c:\wamp64\www\Backend\Hcare_Backend\backend`
    *   Open `.env` file.
    *   Update the database credentials with the ones from InfinityFree:
        ```env
        DB_HOST=sql313.infinityfree.com  <-- Find "MySQL Host Name" in Client Area (usually sql30x or sql1xx)
        DB_NAME=if0_40808406_hcare       <-- Replace with YOUR DB Name (it usually starts with if0_40808406_...)
        DB_USER=if0_40808406             <-- Your Username from screenshot
        DB_PASS=your_password            <-- Your Password (click 'Show' in Client Area)
        
        # IMPORTANT: Set this to your InfinityFree URL
        FRONTEND_URL=http://hcarebackend.great-site.net 
        
        # Ensure this matches your frontend .env
        AES_KEY=s3cr3t_k3y_for_hc4r3_app_2025_ab
        ```


2.  **Upload Files**:
    *   Open FileZilla.
    *   Connect to InfinityFree FTP (Credentials in Client Area).
    *   Navigate to `htdocs` on the remote server.
    *   Create a folder named `backend` inside `htdocs`.
    *   Upload the **contents** of your local `backend` folder into the remote `htdocs/backend` folder.
    *   **Result**: You should see `htdocs/backend/public`, `htdocs/backend/app`, etc.

---

## Part 3: Frontend Deployment (React)

1.  **Update Configuration**:
    *   I have created a file named `.env.production` in your frontend folder.
    *   Open `c:\wamp64\www\Frontend - Healthcare\Hcare_Frontend\.env.production`.
    *   Change the URL to your real InfinityFree domain:
        ```env
        REACT_APP_API_BASE=http://yoursite.rf.gd/backend/public
        ```

2.  **Build the App**:
    *   Open your terminal in `c:\wamp64\www\Frontend - Healthcare\Hcare_Frontend`.
    *   Run the command:
        ```bash
        npm run build
        ```
    *   This will create a `build` folder with optimized files.

3.  **Upload Files**:
    *   In FileZilla, go to the remote `htdocs` folder.
    *   Open your local `build` folder.
    *   Select **all files** inside `build` (`static`, `index.html`, etc.).
    *   Drag and drop them directly into the remote `htdocs` folder.
    *   *Note: Do not upload the "build" folder itself, just its contents.*

---

## Part 4: Final Verification
1.  Visit `http://yoursite.rf.gd` in your browser.
2.  You should see your React app.
3.  Try to login or fetch data to verify the Backend connection.

### Troubleshooting
*   **404 on Refresh**: I have added a `.htaccess` file to your frontend which fixes this. Ensure it was uploaded to `htdocs`.
*   **CORS Errors**: Check the `FRONTEND_URL` in your backend `.env` matches your site URL exactly.

---

## Alternative: Frontend on Vercel

If you prefer to host the Frontend on **Vercel** and Backend on **InfinityFree**:

1.  **Frontend Config**:
    *   Push your `Hcare_Frontend` folder to GitHub.
    *   Import project in Vercel.
    *   Add Environment Variable in Vercel: `REACT_APP_API_BASE` = `http://hcarebackend.great-site.net/backend/public` (Your InfinityFree Backend URL).
    *   Add `REACT_APP_AES_KEY` = `s3cr3t_k3y_for_hc4r3_app_2025_ab`.

2.  **Backend Config (Crucial)**:
    *   In InfinityFree `htdocs/backend/.env`, you **MUST** change:
        ```env
        FRONTEND_URL=https://your-app-name.vercel.app
        ```
    *   *Warning*: InfinityFree's free tier sometimes blocks API calls from external sites (cors/bot protection). If you get "403 Forbidden" or "Network Error", you must switch to hosting **both** on InfinityFree (Part 3 above).
