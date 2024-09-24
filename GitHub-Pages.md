Github Pages is a free web hosting service that allows you to launch static websites from your repositories for free!  
Every GitHub account can have one user site for free and unlimited pages for repository projects. Documentation can be found [here](https://docs.github.com/en/pages).



# Instructions

You may either build a site from scratch or choose a pre-built Jekyll theme. See [Customization](#Customization) for more details. Instructions for setting up pages are also [here](https://pages.github.com/).

## User Pages

1. In a browser, create a repository in GitHub named ***username*.github.io**.  
2. Clone the repository in GitHub Desktop or a terminal with the command:  
```
~ $ git clone https://github.com/<USER>/<USER>.github.io
```
3. Create an *entry file* (either index.html or README.md) in the repository.
``` 
~ $ cd username.github.io
~ $ echo “Hello World” > index.html 
```
4. Publish! 
```
~ $ git add –all
~ $ git commit -m “initial commit”
~ $ git push -u origin main
```
You'll be able to access your page at **https://*username*.github.io.** This is the default directory for all public project sites. To change the domain and for private repositories, you can view the URL in the "Pages" tab in its **Settings**. 

## Project Pages

1. In a browser, create a new repository in GitHub.  
2. Clone the repository in GitHub Desktop or a terminal with the command:  
```
~ $ git clone https://github.com/<USER>/<USER>.github.io
```
3. Create an *entry file* (either index.html or README.md) in the repository.
``` 
~ $ cd username.github.io
~ $ echo “Hello World” > index.html 
```
4. Publish.
```
~ $ git add –all
~ $ git commit -m “initial commit”
~ $ git push -u origin main
```
5. Enable GitHub Pages:
   * Navigate to the repository's **Settings** in a browser. 
   * Click the "Pages" tab.
   * You may either deploy your website using GitHub Actions (see [Customization](#customization)) or from a branch in your repository. Select the branch and the folder that contains the *entry file* and save.
<img src="https://github.com/bunnhimaybe/DocumentationWorkshop/blob/29b3dc8d45dac5779414494ed677313c0fb7b119/images/enable-pages.gif?raw=true" alt="enable pages">



# Deployment

GitHub Pages can either be manually deployed from a branch or with **GitHub Actions**, which is a workflow that will automatically update changes in your repo. 

By default, GitHub Pages are deployed from the `gh-pages` branch and built using **Jekyll**, a static website generator that you can use to create your own webpages. 



# Customization

To use Jekyll, **install Jekyll and Git** and enable **GitHub Actions** in your Repository **Settings**. Jekyll also requires Ruby, RubyGems, and GNU's GCC and Make. Install instructions for Jekyll can be found [here](https://jekyllrb.com/docs/installation/).  

You can choose a Jekyll theme with a **_config.yml** file, which controls various aspects of your site. More details about Jekyll, creating websites and content with Jekyll, and adding Jekyll themes can be found [here](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll).  
Other pages can be created using Markdown files with a YAML block at the beginning. The **_posts** directory will contain blog posts and the **_data** directory will contain data files. Use a **.nojekyll** file to exclude files that you don't want Jekyll to process, such as image assets and build tools.

Alternatively you can:
* use supported themes listed [here](https://pages.github.com/themes/) by specifying it in a **_config.yml** file in the repository
* use a template  
**Example (repository):** [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy): https://chirpy.cotes.page
**Example (files):**  [Kross Bootstrap](https://themefisher.com/products/kross-bootstrap)


## Custom Domains

To use a custom domain for your GitHub Pages site, go to the **Settings** in your repository and click on the "Pages" tab. Subdomains and apex domains are compatible and may be enforced by HTTPS. Note also that `www.website.com` will redirect to `example.com`, and vice versa. 

Publishing from a branch will automatically create a **CNAME** file. If you are instead using a GitHub Actions workflow, the **CNAME** file will have to be created manually. 

Details on setting up custom domains can be found [here](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages).



# Best Practices for GitHub Pages

* easy to navigate with a sitemap
* uses readable fonts 
* content is concise, informative, and free of grammatical errors
* files are well-organized
* content is kept up to date
* use the ``gh-pages`` branch (default)

**Examples:** [square.github.io](square.github.io); [developer.spotify.com](developer.spotify.com)