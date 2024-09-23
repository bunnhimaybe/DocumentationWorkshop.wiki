https://pages.github.com/
https://docs.github.com/en/pages 

Github Pages allows you to host static websites from your repositories for free! Every GitHub account can have one user site for free and unlimited pages for repository projects. 

## Instructions
1. Create a repository named *<username>*.github.io (it must match exactly). 
2. Clone the repository using...
* GitHub Desktop
* terminal: ``~ $ git clone https://github.com/username/username.github.io``
3. Create an index.html file and you're done!!! 
~ $ cd username.github.io
~ $ echo “Hello World” > index.html
4. Publish! You can access your page at https://*<username>*.github.io
~ $ git add –all
~ $ git commit -m “initial commit”
~ $ git push -u origin main
* https://username.github.io is the default for all project sites (unless private – view “Pages” for domain)

### Custom domain 
– Create CNAME file containing the URL 
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages 

* you can even use your own custom domain by creating a file named CNAME that includes the URL. 
* you can also just make a README to edit the auto-generated webpage that GitHub makes for you. 
* examples - square.github.io, developer.spotify.com, netflix.github.io
* documentation - there's a lot you can do with your pages! 
- README.md --> index.html 
- redirects: www <--> example.com


https://pages.github.com/themes/
https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll
* GitHub Pages are powered by **Jekyll**, a static website generator. They have themes that you can use and edit with Markdown text. You have to download it and it also requires Ruby/RubyGems and GNU Make/GCC. However, you can either use supported themes or public theme repositories. 

- README.md --> index.html 
- redirects: www <--> example.com

## Themes
* Pages built with Jekyll - uses GitHub Actions https://docs.github.com/en/actions/writing-workflows  
- Themes https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll#adding-a-theme / https://pages.github.com/themes/ 
- ex: Just the Docs https://just-the-docs.com/ / https://github.com/just-the-docs/just-the-docs
- Markdown syntax 

- free HTML templates - ex: Kross https://themefisher.com/products/kross-bootstrap / https://html5up.net/