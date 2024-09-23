https://docs.github.com/en/communities/documenting-your-project-with-wikis  
Wikis are a section in public repositories used to host long-form documentation.  
Wikis for *public* repositories are openly visible, but can only be edited by people with write access by default (and can be changed in the settings). In *private* repositories, wikis are only available to those with access.

## Instructions
To set up a Wiki, go to the repository's **Settings**.  
In the **General** tab, click the checkbox under the label **Features**.  
In the top right corner, there are buttons to **Add pages** to the Wiki and **Edit** the page you are on. 



## Editing
You can edit Wikis in three ways: 
1. **Locally**  
After cloning your repository in the terminal, navigate into it and clone your wiki inside by using the command:  
```$ git submodule add <https://github.com/username/repository.wiki.git>```
2. **In-browser**
3. **Using GitHub Desktop**  

Create a custom sidebar by creating a **_Sidebar.md** file.  
Create a custom footer by creating a **_Footer.md** file.  
Format with any text-formatting markup library, listed here: https://github.com/github/markup  



## Examples  
This public repository includes helpful resources for creating an effective Wiki with tips, guidelines, FAQs, and good examples: https://github.com/MyHoneyBadger/awesome-github-wiki  

**Best Practices for Wikis:**  
* detailed
* up-to-date 
* well-structured and easy to navigate 
* uses Markdown formatting
* doesn't repeat information from README
An example: https://github.com/internetarchive/openlibrary/wiki