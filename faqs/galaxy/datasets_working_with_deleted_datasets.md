---
title: Working with deleted datasets
area: datasets
box_type: tip
layout: faq
contributors: [jennaj, garimavs]
---

Deleted datasets and histories can be recovered by users as they are retained in Galaxy for a time period set by the instance administrator. Deleted datasets can be undeleted or permanently deleted within a History. To show deleted or hidden datasets, click **Include deleted** (the trash counter) or **Include hidden** (the eye-slash counter) at the top of the History panel.

- To review or adjust an individual dataset:
    1. Click **Include deleted** to show it.
    2. If it is only deleted, but not permanently deleted, you can recover or purge it.
        - Click on its **Undelete** icon to recover the dataset, making it active and accessible to tools again.
        - To purge the dataset and remove it from the account quota calculation, click **Select Items** (the checkbox icon) at the top of the History panel, check the dataset, click **n of N selected**, and choose **Delete (permanently)**.

- To review or adjust multiple datasets in batch:
    1. Click on the checked box icon {% icon galaxy-selector %} near the top left of the history panel (**Select Items**).
    2. Check the datasets you want to modify, click **n of N selected**, and choose your option (for example **Hide**, **Unhide**, **Delete**, **Undelete**, or **Delete (permanently)**).
