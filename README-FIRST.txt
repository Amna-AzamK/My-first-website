DEV WEEKENDS: FIRST WEBSITE STARTER
====================================

WHAT IS INCLUDED
- index.html: home page
- about.html: second page
- third-page-starter.html: starter for your capstone third page
- style.css: design shared by all pages

1. OPEN THE WEBSITE ON YOUR COMPUTER
- Extract this ZIP file.
- Open the extracted folder.
- Double-click index.html. It should open in your browser.
- Click Home, About and My Goals to test the links.

2. EDIT IT IN VS CODE
- Open VS Code.
- Choose File > Open Folder.
- Select the extracted dev_weekends_first_website folder.
- Open an HTML file and edit the text between the tags.
- Save with Ctrl+S, then refresh the browser.

3. INSTALL GIT AND MAKE A LOCAL REPOSITORY
Open the folder in VS Code, then open Terminal > New Terminal.
Run these commands one at a time:

git init
git add .
git commit -m "Create my first website"

If Git asks for your identity, set it using your own name and email:
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

Then repeat the commit command if needed.

4. PUBLISH WITH GITHUB PAGES
- Create/sign in to your GitHub account.
- Create a NEW public repository, for example: my-first-website
- Do not add a README or other files when creating it.
- On the repository page, copy the HTTPS repository URL.
- In the VS Code terminal, connect and push your project:

git branch -M main
git remote add origin PASTE_YOUR_REPOSITORY_URL_HERE
git push -u origin main

- On GitHub, open the repository's Settings.
- Open Pages.
- Under Build and deployment, choose Deploy from a branch.
- Select branch main and folder /(root), then Save.
- Wait a few minutes. GitHub Pages will show your published website address.

5. CHECK BEFORE THE DEADLINE
- Open the published address in a private/incognito browser window.
- Test all three navigation links.
- Check that the text and layout display correctly on a phone-sized screen.
- Keep the repository public if the course instructions require it.

HOW A WEB PAGE REACHES A VISITOR
1. A visitor enters your website address in a browser.
2. DNS helps the browser find the server's IP address for that domain.
3. The browser connects to the server using HTTPS.
4. The browser requests the page files, such as index.html and style.css.
5. The server sends the files back in a response.
6. The browser reads the HTML to understand the page structure.
7. The browser uses CSS to style the page and displays it to the visitor.

IMPORTANT LEARNING NOTE
This is a starter project, not a substitute for the course exercises. Before submitting,
read the HTML tags, change the sample text to your own words, and make the third page
your own. Follow any extra requirements from your instructor.
