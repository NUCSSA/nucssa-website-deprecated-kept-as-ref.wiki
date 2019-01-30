## Why
虽然task有时候很简单以至于感觉PR多此一举，但是PR有助于让大家了解互相的代码，互相学习以及及时发现问题提出整改意见。

---
> Our GitHub repo enforces PR with at least 2 approvals to merge to master.
---

## Workflow
1. Create a new branch and work on it.  
   I usually name the branch with `username-issue#`, but it's just personal preference for easy management. 
2. Create a **PR**
3. At least 2 approvals is required to merge to `master` branch
4. Deploy to GitHub Pages:  
    ```sh
    npm run deploy
    ```