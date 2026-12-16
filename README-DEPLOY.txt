DEPLOY TO GITHUB PAGES (static site, no build)
 1. Create the GitHub account (use Doaa's email, turn on two-factor, add yourself as collaborator).
 2. Create a PUBLIC repo. For the cleanest link name it exactly USERNAME.github.io  ->  https://USERNAME.github.io
    (any other repo name gives https://USERNAME.github.io/REPO-NAME ).
 3. Upload everything in this folder to the repo root (index.html must be at the root).
 4. Repo > Settings > Pages > Deploy from a branch > main > / (root) > Save. Wait a minute or two.
 5. Update the site address: in index.html replace YOUR-DOMAIN.com with USERNAME.github.io (or USERNAME.github.io/REPO-NAME).
 6. When Doaa approves the content, delete the <meta name="robots" content="noindex, nofollow"> line.
 - Update later: edit or upload files on GitHub and the site redeploys automatically.
 - GitHub Pages terms say it is not meant for sites primarily facilitating commercial transactions. This site is informational and booking happens on Jane, but GitHub decides how to apply it. Netlify's free plan allows commercial sites if you want a safer option.
 - 404.html works as the error page for a user site (USERNAME.github.io). On a project-site path its "home" button points to the wrong place.
 - To replace the portrait or video keep the same file names (images/doaa-portrait.jpg, video/intro.mp4).
 - Still to confirm with Doaa: CRPO number, fees, insurance, languages, cancellation fee amount.
