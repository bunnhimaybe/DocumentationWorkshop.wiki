All GitHub repositories have a section called a **Wiki** that can be used to host long-form documentation. Details can be found [here](https://docs.github.com/en/communities/documenting-your-project-with-wikis).
Wikis for *public* repositories are openly visible, but can only be edited by people with write access by default (and can be changed in the **Settings**). In *private* repositories, wikis are only available to those with access.



# Instructions

To set up a Wiki, go to the repository's **Settings**. In the **General** tab, click the checkbox under the label **Features**.  

<img src="https://github.com/bunnhimaybe/DocumentationWorkshop/blob/29b3dc8d45dac5779414494ed677313c0fb7b119/images/enable-wiki.gif?raw=true" alt="enable wikis">

<br/>Then, click **Create the first page** to initialize the Wiki. 

<img src="https://github.com/bunnhimaybe/DocumentationWorkshop/blob/master/images/initialize-wiki.png?raw=true">

<br/>In the top right corner, there are buttons to **Add pages** to the Wiki and **Edit** the page you are on. 

<img src="https://github.com/bunnhimaybe/DocumentationWorkshop/blob/master/images/wiki.png?raw=true">

## Editing

Format Wikis with any text-formatting markup library, listed [here](https://github.com/github/markup) with more details. You make edits in three ways: 
1. **In-browser**
2. **Using GitHub Desktop**  
2. **Locally**: After cloning your repository in the terminal, navigate into it and clone your wiki inside by using the command:  
```
$ git submodule add <https://github.com/username/repository.wiki.git>
```

Create a custom sidebar by creating a **_Sidebar.md** file.  
Create a custom footer by creating a **_Footer.md** file.  


## Best Practices for Wikis:

This public repository includes helpful resources for creating an effective Wiki with tips, guidelines, FAQs, and good examples: https://github.com/MyHoneyBadger/awesome-github-wiki  

**Example:** https://github.com/internetarchive/openlibrary/wiki

Effective Wikis are: 
* up-to-date 
* detailed and well-formatted
* well-structured and easy to navigate 
* doesn't repeat information from the README
