# Machine Learning for Textual Data

**Master 2 Humanités numériques · Université Lumière Lyon 2 · 2026–2027**

This page holds everything for the course: the slides, the lab notebooks (called **TD**), the solutions and the homework.
New material is added before each session.

You do **not** need to install anything to follow the course. Everything works in your web browser.
This page explains, step by step:

1. [How to open a TD in Google Colab](#1-open-a-td-in-google-colab-easiest) (the easiest way)
2. [How to open a TD in Kaggle](#2-open-a-td-in-kaggle) (if you prefer Kaggle)
3. [How to download the course to your computer](#3-download-the-course-to-your-computer), and get the new sessions later

> **A few words you will meet**
> - A **notebook** (a file ending in `.ipynb`) is a document that mixes text and small pieces of Python code that you can run.
> - **Google Colab** and **Kaggle** are free websites that open and run notebooks. You only need a Google account (Colab) or a Kaggle account.
> - **GitHub** is the website you are reading now. It stores the course files.
> - **git** is a program that copies the course files to your computer and updates them. It is optional.

---

## The sessions

| Session | Topic | Slides | TD (to do in class) | Solution |
|---|---|---|---|---|
| 1 | Introduction to NLP | [PDF](lecture1/slides/lecture1.pdf) | [Open in Colab](https://colab.research.google.com/github/pegahani/natural-language-processing-digital-humanities/blob/main/lecture1/td/TD1-first-contact-with-text.ipynb) | [Open in Colab](https://colab.research.google.com/github/pegahani/natural-language-processing-digital-humanities/blob/main/lecture1/td/TD1-first-contact-with-text-SOLUTION.ipynb) |

---

## 1. Open a TD in Google Colab (easiest)

1. In the table above, click **Open in Colab** in the "TD" column.
2. Sign in with your Google account if Colab asks you to.
3. **Important:** click **File → Save a copy in Drive**. A new tab opens with *your own copy* (its name starts with "Copy of").
   Work **in this copy**: it is saved in your Google Drive, in a folder called *Colab Notebooks*.
   If you skip this step, your work is lost when you close the page.
4. Run the cells one by one, from the top, with **Shift + Enter**.
   The first cell installs some tools: it takes 1 to 2 minutes, this is normal.

You do **not** need a GPU: keep the default settings.

**To find your work again later:** go to [colab.research.google.com](https://colab.research.google.com), or open the *Colab Notebooks* folder in your Google Drive.

**If you have a notebook file on your computer** (for example one you downloaded): in Colab, click **File → Upload notebook** and choose the file.

**If the novel does not download in TD1** (the website Project Gutenberg is sometimes down):
1. Download [les-trois-mousquetaires.txt](lecture1/td/data/les-trois-mousquetaires.txt): on the page that opens, click the **download** button (the arrow pointing down, at the top right of the text).
2. In Colab, click the **folder icon** 📁 on the left, then the **upload icon** (a page with an arrow pointing up), and choose the file.
3. Run the cell again.

---

## 2. Open a TD in Kaggle

Kaggle does not open GitHub links directly, so you first download the notebook to your computer.

**Step A: download the notebook**
1. In the folder of the session (for example [lecture1/td](lecture1/td)), click the notebook's name, for example `TD1-first-contact-with-text.ipynb`.
2. Click the **download** button (the arrow pointing down, at the top right of the file).
   The file is saved in your *Downloads* folder.

**Step B: open it in Kaggle**
1. Go to [kaggle.com](https://www.kaggle.com) and sign in.
2. Click **Create** (on the left), then **Notebook**.
3. In the new notebook, click **File → Import Notebook**, and choose the file you downloaded.
4. **Turn on the Internet**, otherwise the TD cannot install its tools or download texts and models:
   in the panel on the right, open **Session options** and switch **Internet** on.
   The first time, Kaggle asks you to verify your account with your phone number. This is free.
5. Run the cells one by one with **Shift + Enter**. Kaggle saves your work automatically in **Your Work**.

**If the novel does not download in TD1:** download [les-trois-mousquetaires.txt](lecture1/td/data/les-trois-mousquetaires.txt) as in Step A.
In Kaggle, click **Add Input → Upload** (panel on the right) and upload the file. Then add a new code cell at the top of the notebook with this line and run it:

```
!cp /kaggle/input/*/les-trois-mousquetaires.txt .
```

---

## 3. Download the course to your computer

This is **optional**: you only need it if you want the files on your own computer.

### The simple way: a ZIP file

1. At the top of [this page](https://github.com/pegahani/natural-language-processing-digital-humanities), click the green **Code** button, then **Download ZIP**.
2. Unzip the file (double-click on it). You now have a folder with all the course.

For a new session, download the ZIP again.

### With git (gets the new sessions in one command)

**Install git once:**
- **Windows:** download it from [git-scm.com](https://git-scm.com/download/win) and install it with the default options.
- **Mac:** open the **Terminal** app (search "Terminal" with Spotlight), type `git --version` and press Enter. If git is missing, the Mac offers to install it: accept.
- **Linux:** in a terminal, type `sudo apt install git`.

**Open a terminal:** on Windows, open **Git Bash** (installed with git); on Mac or Linux, open **Terminal**.

**The first time: copy the course (`git clone`).** Type these two lines, pressing Enter after each one:

```
cd Documents
git clone https://github.com/pegahani/natural-language-processing-digital-humanities.git
```

The first line goes into your *Documents* folder. The second one creates there a folder
`natural-language-processing-digital-humanities` with all the course.

**Before each new session: get the new files (`git pull`).** Type:

```
cd Documents/natural-language-processing-digital-humanities
git pull
```

The new lectures and TDs appear in the folder.

> ⚠️ **Do not work directly in this folder.** If you change a file there, `git pull` may refuse to update.
> Copy the notebook somewhere else first (for example in a folder `my-NLP-work`), and work on the copy.
> If `git pull` complains anyway, the safest is to delete the folder `natural-language-processing-digital-humanities` and do `git clone` again
> (your copies in `my-NLP-work` are not touched).

---

## Questions?

Ask during the session, or write to your teacher: [pegah.alizadeh@univ-lyon2.fr](mailto:pegah.alizadeh@univ-lyon2.fr).
