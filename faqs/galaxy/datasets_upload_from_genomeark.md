---
title: Upload datasets from GenomeArk
area: data upload
box_type: tip
layout: faq
contributors: [nekrut]
---

1. Open the file {% icon galaxy-upload %} __upload__ menu
2. Click on **Choose Remote Files** (**Choose from repository** before Galaxy 26.2)
3. Click on the **Genome Ark** button and then click on **species**

You can find the data by following this path: `/species/${Genus}_${species}/${specimen_code}/genomic_data`. Inside a given datatype directory (*e.g.* `pacbio`), select all the relevant files individually until all the desired files are highlighted and click **Add Selected Files** (**Select** before Galaxy 26.2), then **Start**. Note that there may be multiple pages of files listed. Also note that you may not want every file listed.