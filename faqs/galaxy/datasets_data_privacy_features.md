---
title: How to set Data Privacy Features?
area: histories
box_type: tip
layout: faq
contributors: [jennaj,desmond-jasper]
---

Privacy controls are only enabled if desired. Otherwise, datasets by defaults remain private and unlisted in Galaxy. This means that a dataset you've created is virtually invisible until you publish a link to it.

Below are three optional steps to setting private Histories, a user can make use of any of the options below depending on what the user want to achieve:

1. Changing the privacy settings of individual dataset.

   - Click on the dataset's {% icon galaxy-pencil %} **pencil icon**
   - Open the **Permissions** tab. It has two fields: **manage permissions** (who can change the permissions) and **access** (who can use the dataset)
   - To make the dataset private, select only your own role (your email address) under **access**
   - Click on **Save**

   To share the dataset with other people, share its history instead: see [Sharing your History]({% link faqs/galaxy/histories_sharing.md %}).

   ![gif of the process described above, in Galaxy](https://galaxyproject.org/learn/privacy-features/set-perm.gif)

   *Note*: Adding additional roles to the 'access' permission along with your "private role" does not do what you may expect. Since roles are always logically added together, only you will be able to access the dataset, since only you are a member of your "private role".

2. Make all datasets in the current history private.

   - Open the **History Options** menu {% icon galaxy-history-options %} at the top of your history panel and select **Share & Manage Access**
   - Open the **Make Private** tab and click **Make History Private**
   - This also sets the default settings for all new datasets in this history to private.

   ![gif of the process described above, in Galaxy](https://galaxyproject.org/learn/privacy-features/this-hist-priv-perm.gif)

3. Set the default privacy settings for new histories

   - Go to **Top bar -> *your username* -> Preferences -> Set Dataset Permissions for New Histories**
   - Turn **Make new datasets private** on or off. The change is saved immediately
   - To choose the roles yourself, click **Show advanced options.**, select them, and click **Save Permissions**

   ![gif of the process described above, in Galaxy](https://galaxyproject.org/learn/privacy-features/new-hist-perm.gif)

   *Note*: Changes made here will only affect histories created after these settings have been stored.
