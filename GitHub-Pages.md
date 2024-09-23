https://pages.github.com/  
https://docs.github.com/en/pages 

Github Pages allows you to host static websites from your repositories for free! 
Every GitHub account can have one user site and unlimited pages for repository projects. 

## Instructions
### To create a user page: 
1. Create a repository named ***username*.github.io** *exactly*. 
2. Clone the repository in a browser, using GitHub Desktop, or a terminal with the command:  
``~ $ git clone https://github.com/username/username.github.io``
3. Create an entry file (can be index.html or README.md) in the repository. Terminal commands:  
``~ $ cd username.github.io``  
``~ $ echo “Hello World” > index.html``
4. Publish:  
``~ $ git add –all``  
``~ $ git commit -m “initial commit”``  
``~ $ git push -u origin main``  

You can access your page at https://***username*.github.io**. It will be the default for all public project sites (*username*.github.io**/repo**).  
You can view the URL for private projects under "Pages" in the repository settings and can be enforced using HTTPS.
**www.website.com** will redirect to **example.com**, and vice versa.  

## Custom domains
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages  
Go to the repository settings and click on the **Pages** tab to use your own custom domain as your GitHub Page.  
You can also create a file in the host folder named **CNAME** that includes the URL.  
**Example:** developer.spotify.com  
**www.website.com** will redirect to **example.com**, and vice versa. 

## Customization
GitHub Pages are built using **Jekyll,** a static site generator that uses Markdown formatting: https://jekyllrb.com/docs  
Jekyll must be downloaded and requires Ruby, Ruby Gems, and GNU's GCC and Make. It can be used to add and personalize themes.  
https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll#adding-a-theme  

There are also supported themes that don't require Jekyll: https://pages.github.com/themes/  
To use them, edit your **_config.yml** file and include "theme: THEME-NAME".  
You can use a custom theme by including "remote_them: THEME-NAME".  
You can also download free HTML templates and importing them to your repository. 
**Example:** https://themefisher.com/products/kross-bootstrap 


