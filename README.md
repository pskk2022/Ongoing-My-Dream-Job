# Dream Job Prompter

A website that shows visitors how a prompt makes a picture. A visitor picks a crayon or writes their own job and place, then chooses male or female. The prompt fills in to match, and the robot coloring page for that choice appears next to it.

The jobs are Teacher, Doctor, Engineer, Police and Bomba. The whole site, including the prompt, works in English and Bahasa Melayu.

## What's in this folder

| File | What it does |
| --- | --- |
| `index.html` | The page |
| `style.css` | The look: crayons, prompt card and layout |
| `script.js` | All the words (English and Bahasa Melayu), the prompt, the list of jobs and how everything updates |
| `images/` | The 10 coloring pages, one male and one female for each job: `teacher-male.jpg`, `teacher-female.jpg` and the same for `doctor`, `engineer`, `police` and `bomba` |

No build step or install is needed. The pictures go in the `images` folder (as here). They also work next to `index.html` or in a folder called `Image`.

## Picture names

The site looks for these names, and shows the first one it finds:

| Job | Male | Female |
| --- | --- | --- |
| Teacher | `teacher-male.jpg`, then `teacher.jpg` | `teacher-female.jpg` |
| Doctor | `doctor-male.jpg`, then `doctor.jpg` | `doctor-female.jpg` |
| Engineer | `engineer-male.jpg`, then `engineer.jpg` | `engineer-female.jpg` |
| Police | `police-male.jpg`, then `police.jpg` | `police-female.jpg` |
| Bomba | `bomba-male.jpg`, then `bomba.jpg`, then `firefighter.jpg` | `bomba-female.jpg` |

Until a picture exists, its crayon shows **soon** (**segera** in BM) and the page says "coming soon". To add one, open the `images` folder on GitHub, click **Add file → Upload files**, and upload it with the right name. Use lowercase letters, because GitHub Pages treats `Teacher-Female.JPG` as a different file. It appears on the site by itself within a few minutes. You don't need to change any code.

## How it works for visitors

- **Pick a crayon:** the Job and Place lines fill in and the prompt updates.
- **Write your own:** type in the Job and Place lines. The words in the prompt change as you type.
  - If the job matches a ready picture, that picture is used. It also works with other words, such as cikgu, guru, doktor, jurutera, polis, firefighter and ahli bomba.
  - For any other job, the page says there is no ready picture yet.
- **Choose male or female:** the prompt updates, and the picture for that choice appears.
- **Copy prompt** copies the whole prompt, including the Job, Place and Gender lines, ready to paste into an image generator.
- **Start over** clears everything for the next visitor.
- **BM / EN** at the top right switches the whole site between Bahasa Melayu and English, including the prompt. A crayon's job and place switch language too; words a visitor typed stay as they wrote them. The choice is remembered on that device.

## Put it online with GitHub Pages

1. Sign in at [github.com](https://github.com) and create a **new repository**, for example `dream-job-prompter`. Make it **Public**: on a free GitHub account, Pages only works for public repositories.
2. On the new repository page, click **uploading an existing file** (or **Add file → Upload files**).
3. On your computer, open this folder and select **everything inside it**: `index.html`, `style.css`, `script.js`, `README.md` and the `images` folder. Drag them onto the GitHub page (the folder keeps its name), then click **Commit changes**.
   `index.html` must be at the top level of the repository, not inside another folder.
4. Open the repository's **Settings**. In the sidebar under **Code and automation**, click **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. Wait a minute or two, then refresh the Pages settings. The link to your site appears at the top, for example `https://your-username.github.io/dream-job-prompter/`.

## Update a file

Upload the new file with the same name (**Add file → Upload files**) and commit. GitHub replaces the old one. Wait a minute or two, then press **Ctrl + F5** on the site to load the new version.

To delete a file, open it on GitHub, click **⋯** near the top right, choose **Delete file**, then **Commit changes**.

## Change the words or the prompt

All the words on the page are at the top of `script.js` in `TEXT`: once in English (`en`) and once in Bahasa Melayu (`ms`). Each language has its own prompt in `template`. Keep these markers where the visitor's choices should go:

- `{job}` for the job
- `{place}` for the place
- `{gender}` for male or female (Lelaki or Perempuan in BM)
- `{a}` (English only) for "a" or "an", chosen to match the job

The `Job:`, `Place:` and `Gender:` lines (`Kerjaya:`, `Tempat:` and `Jantina:` in BM) are added above the prompt automatically.

## Add or change a job

All jobs are listed in `JOBS` in `script.js`. Each job has:

- `id`: a short lowercase name, also used in links (`#doctor-female`)
- `name`: the job as it appears on the crayon and in the prompt, in English (`en`) and Bahasa Melayu (`ms`)
- `place`: the place that fills in when this job is picked, in both languages
- `also`: other words visitors might type for this job
- `icon`: one of the icons in `ICONS` (`chalkboard`, `flame`, `badge`, `stethoscope`, `gear` or `robot`)
- `crayon` and `ink`: the crayon color, and a darker shade for the visitor's words
- `pictures`: the file names to look for, for male and for female
- `scene`: a few words describing the picture, in both languages, for people who use screen readers

To add a job, copy one entry, change its values, and upload its pictures into the `images` folder.

## Direct links

Add `#`, the job's id and, if you like, `-male` or `-female` to the end of the site address:

```
https://your-username.github.io/dream-job-prompter/#teacher-female
```

## Try it on your computer

To try the site before you upload it, double-click `index.html` to open it in a browser.
