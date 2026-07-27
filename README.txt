SERENA DORSETT — PORTFOLIO WEBSITE
==================================

Everything is in this folder. No database, no PHP, nothing to install.

  index.html      the whole page — text, layout and styling
  images/         the photos
  favicon.svg     the little icon in the browser tab
  robots.txt      lets Google index the site
  .nojekyll       needed for GitHub Pages, leave it alone


-----------------------------------------------------------------
PUTTING IT ON GITHUB PAGES
-----------------------------------------------------------------

1. On github.com, click + (top right) > New repository.
   Name it whatever you like. Set it to Public. Create it.

2. On the new repo page, click "uploading an existing file".

3. Open this folder, select ALL the items inside it — index.html,
   the images folder, favicon.svg, robots.txt and .nojekyll — and
   drag them onto the page.

   Important: upload the CONTENTS of the folder, not the folder
   itself. index.html has to sit at the top level of the repo.

   If .nojekyll is hidden on your computer, press Ctrl+H (Windows)
   or Cmd+Shift+. (Mac) to show hidden files.

4. Click "Commit changes".

5. Go to Settings > Pages.
   Under "Build and deployment", set Source to "Deploy from a
   branch", branch "main", folder "/ (root)". Save.

6. Wait about a minute, then refresh. The address appears at the
   top of that page and looks like:

       https://yourusername.github.io/repo-name/

Own domain instead?
   In Settings > Pages there's a "Custom domain" box. Put the
   domain in there, then at your domain registrar add a CNAME
   record pointing to yourusername.github.io. Tick "Enforce HTTPS"
   once it goes green.

To update anything later, open the file on GitHub, click the pencil
icon, edit, and commit. The site rebuilds on its own in a minute.


-----------------------------------------------------------------
EDITING THE PAGE
-----------------------------------------------------------------

Open index.html in any text editor (Notepad works, VS Code is
nicer). The file is split into commented sections — HERO, ABOUT,
SELECTED WORK, CREDITS, TRAINING, CONTACT — so search for the one
you want.

Changing text
  Just type over it. Anything between > and < shows on screen.

Adding a credit
  In the CREDITS section, copy one of these blocks and edit it:

      <div class="row">
        <strong>Show name</strong>
        <span class="role">Your part</span>
        <span class="venue">Where and when</span>
      </div>

Swapping a video
  Each video is a link out to YouTube with its thumbnail as the
  button. The eleven-character code appears TWICE in each block —
  once in the link, once in the image. In a share link like
  https://youtu.be/VpseABp8nQs the code is the bit at the end.
  Replace it in both spots:

      href="https://youtu.be/VpseABp8nQs"
      src="https://i.ytimg.com/vi/VpseABp8nQs/maxresdefault.jpg"

Swapping a photo
  Put the new picture in the images folder and change the filename
  in index.html. Portrait-shaped pictures (taller than wide) work
  best. Spares already in the folder:

      images/theatre-portrait-full.jpg   the same photo, uncropped
      images/graduation-alt.jpg          the other graduation shot

Changing the colours
  At the top of the style section there's a short list starting
  with --house. Change a colour there and it updates everywhere.

Changing the display typeface
  The headings and the big name use Playfair Display. To swap it,
  change the font name in TWO places: the fonts link near the top
  of the file, and the line starting  --display:  in the style
  section. Any Google Font works — copy the name from
  fonts.google.com and join words with a + in the link.


-----------------------------------------------------------------
BEFORE SHARING THE LINK
-----------------------------------------------------------------

1. Check the three video titles and credits are right.

2. Read the About paragraphs — they're a draft. They should sound
   like Serena, because casting directors will read them.

3. Replace the About photo with a proper headshot when there is
   one. Chest up, eyes to camera, plain background, even light.
   It's the single biggest improvement available to this page.
