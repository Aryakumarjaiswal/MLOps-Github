## Assume Git to be the basket in which you add items to put in github
### Steps:Create a folder,inside it create new file named welcome.py>in terminal>run git init(isse bucket uss folder me initialise ho jaayega)
### > ab bucket me file daalna hoga.so add files via git add filename
<img width="922" height="428" alt="image" src="https://github.com/user-attachments/assets/77806ad5-797a-4cbd-aaf8-eae76dcde0eb" />
<img width="942" height="391" alt="image" src="https://github.com/user-attachments/assets/79c6e2b0-f35f-4b29-b932-59e78e415942" />

### NOTE:let say you added file in staging area and did commit first time.After that if you modify the same file and you aim to re comit it the you would have to again add it to stagin area by git dd filename then run git commit -m "second commit"


1. Git log:to see all commits in past
<img width="1364" height="718" alt="image" src="https://github.com/user-attachments/assets/2e50716f-0253-4704-98c9-90b6ee392329" />
(for each commit unique SHA id gets generated using which we can again roll back to past commit )
<img width="721" height="409" alt="image" src="https://github.com/user-attachments/assets/e3b694b8-7685-4abd-a09e-b31b27dceb76" />
```plaintext
C:\Users\ARYAN\OneDrive\Desktop\git-mlops>git log
commit fa20a69fe3ad855781927ae279250e093b660ac0 (HEAD -> master)
Author: Aryakumar <aryakumarofficial830@gmail.com>
Date:   Tue Jul 21 22:38:36 2026 +0530

    2nd line added in welcome.py

commit 837806d1aaa1d7512cdb4a62f3f704ee3d1e73d2
Author: Aryakumar <aryakumarofficial830@gmail.com>
Date:   Tue Jul 21 22:32:11 2026 +0530

    First commit created

C:\Users\ARYAN\OneDrive\Desktop\git-mlops>git show fa20a69fe3ad855781927ae279250e093b660ac0 
commit fa20a69fe3ad855781927ae279250e093b660ac0 (HEAD -> master)
Author: Aryakumar <aryakumarofficial830@gmail.com>
Date:   Tue Jul 21 22:38:36 2026 +0530

    2nd line added in welcome.py

diff --git a/welcome.py b/welcome.py
index f2b2fa1..af7d014 100644
--- a/welcome.py
+++ b/welcome.py
@@ -1 +1,3 @@
 print("Welcome to MLOps git tutorial")
+print("Adding text to enforce 1st commit")
+print("Adding text to enforce 2st commit")

C:\Users\ARYAN\OneDrive\Desktop\git-mlops>git log --oneline                           
fa20a69 (HEAD -> master) 2nd line added in welcome.py
837806d First commit created
```

## Moving to past commits
C:\Users\ARYAN\OneDrive\Desktop\git-mlops>git log
commit fa20a69fe3ad855781927ae279250e093b660ac0 (HEAD, master)
Author: Aryakumar <aryakumarofficial830@gmail.com>
Date:   Tue Jul 21 22:38:36 2026 +0530

    2nd line added in welcome.py

commit 837806d1aaa1d7512cdb4a62f3f704ee3d1e73d2
Author: Aryakumar <aryakumarofficial830@gmail.com>
Date:   Tue Jul 21 22:32:11 2026 +0530

    First commit created

C:\Users\ARYAN\OneDrive\Desktop\git-mlops>git checkout 837806d1aaa1d7512cdb4a62f3f704ee3d1e73d2
Previous HEAD position was fa20a69 2nd line added in welcome.py
HEAD is now at 837806d First commit created

C:\Users\ARYAN\OneDrive\Desktop\git-mlops><img width="1365" height="695" alt="image" src="https://github.com/user-attachments/assets/28e7c395-b031-4a94-aefe-b2092d48f40c" />
```
## GIT COMMIT
<img width="3072" height="4080" alt="gmail_images20260722_223833" src="https://github.com/user-attachments/assets/b84a3d1a-010e-4b81-b8aa-bf791b3604ee" />
<img width="3072" height="4080" alt="gmail_images20260722_223818" src="https://github.com/user-attachments/assets/3c267e1c-faf9-4961-aca6-72ef18833ccb" />
<img width="3072" height="4080" alt="gmail_images20260722_223724" src="https://github.com/user-attachments/assets/a749047a-6f84-4a58-a09e-b3df6453a436" />
<img width="850" height="240" alt="image" src="https://github.com/user-attachments/assets/777542c5-bef9-4f28-8549-a35d6ed2f9ac" />
