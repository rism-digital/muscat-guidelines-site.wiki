The English guidelines are edited directly in GitHub, or locally and then pushed to GitHub (i.e., CrowdIn is not used for the English guidelines). For these updates to appear on the guidelines-stage site:


1. On muscat-guidelines-site, go to [Actions and make sure Main deployment](https://github.com/rism-digital/muscat-guidelines-site/actions/workflows/main.yml) is selected. 
<img width="800" height="136" alt="image" src="https://github.com/user-attachments/assets/94d775d3-0057-4dfb-b83b-24f60bd62bfb" />  



2. Click the green `Run workflow` button. Under `Use workflow from`, make sure to select `staging`, then click `Run workflow`.

<img width="481" height="300" alt="image" src="https://github.com/user-attachments/assets/e09df439-8406-4cd5-ab7f-999832847113" />


3. The action will be called `Main deployment` but as long as it says `staging`, the changes are only visible on the staging site.
<img width="500" height="50" alt="image" src="https://github.com/user-attachments/assets/783892da-77e6-471d-bb94-4a813b4645e9" />

4. After a few minutes, the changes will be visible.

5. To publish changes to the live page, repeat step 2 but select `main`. 

## Updating the Latest Changes block 

The file is called `changes`. Add the newest changes to the top. An exact day (April 17) might be useful for currency but this may be removed later (April). The first line of the file **must** be blank, otherwise it will display as code.
