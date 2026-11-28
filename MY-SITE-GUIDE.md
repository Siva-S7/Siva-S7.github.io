# My website: how to publish and edit it

Everything below is done in a web browser on github.com. You do not need to install anything.

---

## Part 1: Publish the site (one time, about 15 minutes)

### Step 1: Make a GitHub account

Go to https://github.com and sign up. **Your username becomes your web address.**
For example, the username `jsmith` gives the site `https://jsmith.github.io`.
Pick something professional, such as your first and last name.

### Step 2: Create your site repository from the al-folio template

1. While logged in, open https://github.com/alshedivat/al-folio
2. Click the green **Use this template** button, then **Create a new repository**.
3. In **Repository name**, type exactly `YOUR-USERNAME.github.io`
   (for example `jsmith.github.io`). Leave it **Public**. Click **Create repository**.

### Step 3: Put your own content in

Either:

- **(Easiest) Ask Claude to do it:** give Claude your username, and it pushes your customized files into the repository.
- **Or do it yourself** (see "Uploading the files yourself" at the bottom).

### Step 4: Allow the site builder to publish

1. In your repository, click **Settings** (top bar), then **Actions → General** (left sidebar).
2. Scroll to **Workflow permissions**, choose **Read and write permissions**, and click **Save**.

### Step 5: Wait for the first build, then turn on Pages

1. Click the **Actions** tab. A job called **Deploy site** runs (yellow dot means building, green check means done). It takes 3–5 minutes.
   (Other jobs on that list may show red X's. That is normal and harmless. Only **Deploy site** matters.)
2. When **Deploy site** is green, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
   For **Branch**, choose **gh-pages** and **/ (root)**, then click **Save**.
4. After about a minute, the site is live at `https://YOUR-USERNAME.github.io`.

---

## Part 2: Edit the site (any time)

**How editing works:** open a file on github.com → click the ✏️ pencil icon (top right of the file) →
make changes → click the green **Commit changes...** button → **Commit changes**.
The site rebuilds automatically, and changes appear in 3–5 minutes. Watch the **Actions** tab if you are curious.

### Which file controls what

| I want to change...                                               | Edit this file                                                                           |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| My name                                                           | `_config.yml`, lines 6–8. Also set `url:` (line 21) to `https://YOUR-USERNAME.github.io` |
| My bio, address, email, or phone on the home page                 | `_pages/about.md`                                                                        |
| My profile photo                                                  | Replace `assets/img/prof_pic.jpg` (upload a new file with that exact name)               |
| Publications                                                      | `_bibliography/papers.bib` (paste BibTeX entries; see below)                             |
| CV page text                                                      | `_pages/cv.md`                                                                           |
| CV PDF                                                            | Replace `assets/pdf/CV.pdf` (upload your PDF with that exact name)                       |
| Teaching                                                          | `_pages/teaching.md`                                                                     |
| Photos ("beyond math" page)                                       | `_pages/beyond-math.md` plus the image files in `assets/img/gallery/`                    |
| Icons at the bottom of the home page (Google Scholar, arXiv, ...) | `_data/socials.yml`                                                                      |
| Name of the photos page in the menu                               | `title:` line at the top of `_pages/beyond-math.md`                                      |

### Things in [square brackets] are placeholders

Search the files above for `[` and replace those parts with your real information.

### Adding a publication

Open `_bibliography/papers.bib` and paste a BibTeX entry (for example from arXiv: "Export BibTeX Citation"). Add an `arxiv` field to get an arXiv button:

```
@article{yourkey2026,
  title   = {On the Rees algebra of something},
  author  = {Name, Your and Ulrich, Bernd},
  journal = {Journal of Algebra},
  year    = {2026},
  arxiv   = {2601.01234},
  selected = {true}
}
```

`selected = {true}` also shows the paper on the home page, once you set `selected_papers: true` in `_pages/about.md`.
Delete the example entry that is already there.
So that your own name shows underlined in the author lists, set `scholar: last_name:` and `first_name:` near line 348 of `_config.yml`.

### Adding a photo

1. Go to the folder `assets/img/gallery/` → **Add file → Upload files** → drop your photo in (use simple file names such as `paris.jpg`, with no spaces) → **Commit changes**.
2. Edit `_pages/beyond-math.md` and copy the block
   ```
   <div class="col-sm-8 col-md-6 mt-3 mt-md-0">
     {% include figure.liquid loading="eager" path="assets/img/gallery/trieste.jpg" title="Trieste, Italy" class="img-fluid rounded z-depth-1" %}
   </div>
   ```
   then change the file name and the title. To show photos side by side, change `col-sm-8 col-md-6` to `col-sm` in each block.

### Something broke?

Open the **Actions** tab, click the failed **Deploy site** run (red X), and read the error. It is usually a typo in a `.yml` file, such as a missing space after a `:`.
You can always undo a change: open the file → **History** → open the earlier version.

---

## Uploading the files yourself (instead of asking Claude)

After Step 2, in your new repository:

1. **Delete the demo pages:** open the `_pages` folder and delete `blog.md`, `books.md`, `dropdown.md`, `news.md`, `plugins.md`, `profiles.md`, `projects.md`, `repositories.md`
   (open each file → `...` menu → **Delete file** → commit).
2. **Upload my files:** unzip `my-site-files.zip`. On the repository front page, click **Add file → Upload files**, drag in **everything inside** the unzipped folder (the folders `_pages`, `_data`, `_bibliography`, `assets` and the files `_config.yml` and `MY-SITE-GUIDE.md`), then click **Commit changes**. Files with the same name are replaced, and the folders merge.
