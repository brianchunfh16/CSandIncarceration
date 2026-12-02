# Technology and Prison Education

Brian Chun · CMSC 224: Computing and Incarceration

[View the live website](https://brianchunfh16.github.io/CSandIncarceration/)

## How to build a website from scratch

This guide uses my Technology and Prison Education site to show how to
build a simple website with HTML and CSS. You need a text editor and a
web browser to build and preview it. You can do those steps offline.
Publishing requires an internet connection and a GitHub account.

### 1. Set up your project folder

Create a folder for your website and open it in a text editor. In VS Code,
choose **File → Open Folder**.

If you’re using GitHub from the start, create a repository on GitHub and
select the option to add a README. In GitHub Desktop, choose
**File → Clone Repository**, select the repo, and choose where to save
your local copy. On a Mac, use **Repository → Show in Finder** to locate
the folder, then open it in VS Code.

I used GitHub Desktop to clone `CSandIncarceration` into my
`Documents/GitHub` folder after my Terminal clone ran into an authentication
error.

### 2. Create and preview your first page

Create `index.html` in your project folder. Start with the basic structure
below and replace the example text with your own.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My first website</title>
</head>
<body>
  <header>
    <h1>My first website</h1>
    <p>Your name</p>
  </header>
  <main>
    <p>Write a sentence about your topic here.</p>
  </main>
</body>
</html>
```

The `<title>` appears in the browser tab. The `<h1>` is the main heading
on the page, and each `<p>` holds a paragraph. Save the file and
double-click it in Finder to open it in your browser. Change the heading,
save again, and refresh to see the change.

### 3. Add sections, navigation, and citations

Give each topic its own `<section>` and `<h2>`. A unique `id` lets a link
jump straight to that section. For example, a link with
`href="#discussion"` jumps to `<section id="discussion">`. An external
link uses the full web address in `href`.

I organized my site around classroom discussion, unreliable software,
technology access, and recommendations for colleges. I used the same
link pattern for citations. For example, `href="#source-hager"` jumps
to the bibliography entry with `id="source-hager"`.

### 4. Add photos and credit their sources

Create an `images` folder beside `index.html` and put your photos there.
Use images you have permission to share. The path in `src` must match the
filename, extension, and capitalization. Add a short `alt` description
and a visible caption that credits the source.

```html
<figure>
  <img src="images/prisonedu.jpg"
       alt="An instructor teaching a class in a U.S. federal prison">
  <figcaption>
    A U.S. federal prison classroom.
    <a href="https://commons.wikimedia.org/wiki/File:US_federal_prison_education.jpg">
      U.S. Department of Justice, Bureau of Prisons
    </a> (public domain).
  </figcaption>
</figure>
```

My site uses three photos, with each caption linking to the original source page.
If a photo fails to load, you may have to check the path(location) of the image and confirm the file is inside
the project folder.

### 5. Add a dropdown exercise

Put a clickable label in `<summary>` and the material you want to reveal
inside the same `<details>` block.

```html
<details>
  <summary>Open the example</summary>
  <p>This text appears when you open the panel.</p>
</details>
```

My “One Assignment, Two Paths” exercise uses this pattern. The panel about
the word processor failing contains two smaller panels for the reader’s
choices. 

### 6. Style the page with CSS

Add a `<style>` block inside `<head>`. You can start with a few rules that set the
page colors, limit the reading width, and keep images within the screen.

```html
<style>
  body {
    margin: 0;
    background: #faf7f0;
    color: #1d302a;
    font: 1.125rem/1.7 Georgia, serif;
  }

  main {
    width: min(48rem, calc(100% - 2rem));
    margin: 0 auto;
  }

  img {
    max-width: 100%;
    height: auto;
  }
</style>
```

My site uses a dark green header, navigation that wraps on smaller
screens, and a print layout. Remember to save and refresh after changing the CSS.


### 7. Commit changes and publish

In GitHub Desktop, review the changed files, write a short commit summary,
and commit them. I used separate commits for the page structure,
bibliography, interactive exercise, images, and styling. Committing itself can be done intuitively, but doing it big bulks or too small changes can be inefficient, as it is often for other "programmers" to view your work. Click
**Push origin** to upload your commits.

In your GitHub repository, open **Settings → Pages**. Choose
**Deploy from a branch**, then select `main` and `/(root)` if your
`index.html` is at the top level of `main`. Save and wait for the
deployment to finish.

My repository started private, and my GitHub plan could not publish Pages
from it. I authorized making the repository public. Codex enabled GitHub
Pages from the root of `main` and verified that the deployed page
contained the title and the interactive exercise.

Open the live URL after publishing. Check that the images load, navigation
links jump to the right sections, citations lead to the bibliography,
and each dropdown opens. Repeat those checks after your final push.

## Resources

- [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Wikimedia Commons classroom photo](https://commons.wikimedia.org/wiki/File:US_federal_prison_education.jpg)
- [Wikimedia Commons laptop photo](https://commons.wikimedia.org/wiki/File:Ruler_and_laptop_on_a_desk_%28Unsplash%29.jpg)
- [Wikimedia Commons tablet photo](https://commons.wikimedia.org/wiki/File:Hybrid_tablet_%28Unsplash%29.jpg)

The article’s readings are listed in the bibliography on the website.

## GenAI assistance

I used Codex to create the starter structure for `index.html` and
to make my in-text citations link to the matching bibliography
entries. I chose and downloaded the photos, and Codex helped add
them to the page using HTML for the images, alt text, and captions.
I used Codex to help organize and expand the “One Assignment,
Two Paths” exercise with nested dropdowns. It also helped polishing the styling of the website itself, especially the interactive panels.  For publishing, I approved making the repository public,
and Codex enabled GitHub Pages from the root of the `main` branch. Also used it to fix up formatting of the README.md file.

## Work log

| Task | What I worked on | Time to estimate |
| --- | --- | --- |
| GitHub setup and troubleshooting | Tried cloning in Terminal, switched to GitHub Desktop after an authentication error, and opened the project in VS Code. | 50–60 min |
| Homepage and article structure | Set up `index.html`, added the title and byline, and organized the article into sections. | 80–90 min |
| Navigation and bibliography | Added links to page sections, matched in-text citations to bibliography entries, and organized five sources. | 60–75 min |
| Interactive exercise | Worked on “One Assignment, Two Paths,” including the expandable panels and choices in the software-failure path. | 80–90 min |
| Images and credits | Found three reusable photos, downloaded them, and added them with captions, credits, and alt text. | 30–60 min |
| CSS and layout | Worked on the header, navigation, reading width, section spacing, image sizing, and print layout. | 90-110 min |
| Git commits, preview, and publishing | Reviewed changes in GitHub Desktop and worked through the publishing process. Codex enabled GitHub Pages after I approved making the repo public. | 50–60 min |
| Writing and documentation | Revised the website text in my own words and prepared the README tutorial. | 100-110 min |

**Technical work (estimated):** 4.5 hours  
**Writing and documentation (estimated):** 4.5 hours  
**Total project time (estimated):** 9 hours