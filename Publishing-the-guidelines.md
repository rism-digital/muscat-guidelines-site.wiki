The English guidelines are edited locally and then pushed to GitHub. For these updates to appear on the guidelines-stage site:



1. Go to [Actions and make sure Main deployment](https://github.com/rism-digital/muscat-guidelines-site/actions/workflows/main.yml) is selected. The message `This workflow has a workflow_dispatch event trigger.` refers to the updates that GitHub received.
<img width="1002" height="312" alt="image" src="https://github.com/user-attachments/assets/06966601-79dc-489d-b66e-7a97dbb1cbf2" />


2. Under the `Run workflow` selector, make sure to select `Use workflow from Branch: staging`, then click `Run workflow`.

<img width="444" height="266" alt="image" src="https://github.com/user-attachments/assets/aca791ad-959e-4f18-b3e5-d4947ed3755f" />

3. The action will be called `Main deployment` but as long as it says `staging`, the changes are only visible on the staging site.
<img width="896" height="90" alt="image" src="https://github.com/user-attachments/assets/783892da-77e6-471d-bb94-4a813b4645e9" />

