If you want to squash the last commits of your history into a single commit you can type following `git` CLI commands:

```
git reset --soft firstusefulcommit~1
git commit -C firstusefulcommit
```

For example if follows the history of a test project:
```
commit 2d114fc82880cab62583ad7395bacd174ee12f58 (HEAD -> master)
Author: Francesco Pretto <ceztko@gmail.com>
Date:   Sat Jan 28 14:08:33 2023 +0100

    Second useful commit

commit e7f95d30023ed2954cdd8a7b9d41d70af2651396
Author: Francesco Pretto <ceztko@gmail.com>
Date:   Sat Jan 28 14:08:14 2023 +0100

    First useful commit

commit cd1d2f1e6b85dbbd110dc39fa10ad01e2a1866db
Author: Francesco Pretto <ceztko@gmail.com>
Date:   Sat Jan 28 14:07:47 2023 +0100

    Initial commit
```

Suppose you want to squash last couple of commits and reuse the same commit message of "First useful commit". You can do:

```
git reset --soft e7f95d30023ed2954cdd8a7b9d41d70af2651396~1
git commit -C e7f95d30023ed2954cdd8a7b9d41d70af2651396

```

and you end with this history:

```
commit ecfabcec7da336baf8ed06c756007fae7605c572 (HEAD -> master)
Author: Francesco Pretto <ceztko@gmail.com>
Date:   Sat Jan 28 14:08:14 2023 +0100

    First useful commit

commit cd1d2f1e6b85dbbd110dc39fa10ad01e2a1866db
Author: Francesco Pretto <ceztko@gmail.com>
Date:   Sat Jan 28 14:07:47 2023 +0100

    Initial commit
```