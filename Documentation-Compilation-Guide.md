Certainly! I'll provide the content formatted specifically for the GitHub wiki, ensuring that all the links work correctly. You can copy and paste this directly into your GitHub wiki text box.

---

# Building and Updating the Documentation

This guide provides instructions on how to compile and display the project's documentation, as well as an overview of the syntax used for generating it. The documentation is built using **Sphinx** and written in **reStructuredText** (reST).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Compiling the Documentation](#compiling-the-documentation)
  - [Step 1: Install Sphinx and Required Themes](#step-1-install-sphinx-and-required-themes)
  - [Step 2: Navigate to the `docs` Directory](#step-2-navigate-to-the-docs-directory)
  - [Step 3: Build the Documentation](#step-3-build-the-documentation)
  - [Step 4: View the Documentation](#step-4-view-the-documentation)
- [Adding New Documentation](#adding-new-documentation)
  - [Creating a New Documentation Page](#creating-a-new-documentation-page)
  - [Updating the Table of Contents](#updating-the-table-of-contents)
  - [Rebuilding the Documentation](#rebuilding-the-documentation)
- [Additional Tips](#additional-tips)
- [Need Help?](#need-help)

---

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.x**
- **pip** (Python package installer)
- **Sphinx** (documentation generator)
- **sphinx\_rtd\_theme** (Read the Docs theme)

## Compiling the Documentation

Follow these steps to compile and view the project's documentation.

### Step 1: Install Sphinx and Required Themes

Install Sphinx and the Read the Docs theme using `pip`:

```bash
pip install sphinx sphinx_rtd_theme
```

### Step 2: Navigate to the `docs` Directory

From the root of the project, navigate to the documentation directory:

```bash
cd docs
```

### Step 3: Build the Documentation

Use the provided `Makefile` to build the HTML documentation:

```bash
make html
```

This command generates the documentation in HTML format and places it in the `build/html` directory.

### Step 4: View the Documentation

Open the generated `index.html` file in your web browser:

- **On macOS:**

  ```bash
  open build/html/index.html
  ```

- **On Linux:**

  ```bash
  xdg-open build/html/index.html
  ```

- **On Windows:**

  Use the file explorer to navigate to `build/html` and open `index.html`.

---

## Adding New Documentation

To include new documentation or update existing content, follow these steps.

### Creating a New Documentation Page

1. **Navigate to the `source` Directory:**

   ```bash
   cd source
   ```

2. **Create a New `.rst` File:**

   Create a new reStructuredText file for your documentation (e.g., `new_feature.rst`):

   ```bash
   touch new_feature.rst
   ```

3. **Write Your Documentation:**

   Open the new file in a text editor and add your content using reStructuredText syntax.

   ```bash
   nano new_feature.rst  # Replace 'nano' with your preferred editor
   ```

### Updating the Table of Contents

To include your new page in the documentation's navigation:

1. **Edit `index.rst`:**

   Open `index.rst` in the `source` directory.

   ```bash
   nano index.rst
   ```

2. **Add Your New File to the TOC:**

   Modify the `toctree` directive to include your new file:

   ```rst
   .. toctree::
      :maxdepth: 2
      :caption: Contents:

      existing_page
      new_feature  # Add your new file here without the .rst extension
   ```

3. **Save and Close the File.**

### Rebuilding the Documentation

After adding new content:

1. **Return to the `docs` Directory:**

   ```bash
   cd ..
   ```

2. **Clean the Previous Build (Optional):**

   ```bash
   make clean
   ```

3. **Build the Documentation:**

   ```bash
   make html
   ```

4. **View the Updated Documentation:**

   Open `build/html/index.html` in your web browser to see your changes.

---

## Additional Tips

- **Ensure All Dependencies Are Installed:**

  If you encounter errors during the build process, make sure all required Python packages are installed in your environment:

  ```bash
  pip install -r requirements.txt
  ```

- **Handling Theme Errors:**

  If you receive an error about a missing theme (e.g., `sphinx_rtd_theme`), install it using `pip` as shown in Step 1.

- **Cleaning the Build:**

  To remove old build files before rebuilding, run:

  ```bash
  make clean
  ```

- **Updating Sphinx Configuration:**

  The Sphinx configuration file `conf.py` is located in the `source` directory. You can modify it to adjust settings like extensions, themes, and paths.

- **Including Custom Static Files:**

  Place custom CSS or JavaScript files in the `_static` directory within `source` and reference them in `conf.py`.

---

## Need Help?

If you have questions or need further assistance:

- **Consult the Sphinx Documentation:**

  [Sphinx Official Documentation](https://www.sphinx-doc.org/en/master/)

- **Learn More About reStructuredText:**

  [reStructuredText Primer](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html)

