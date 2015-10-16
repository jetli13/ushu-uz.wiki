Git workflow

**Начало:**
$ git checkout -b {branch} develop
Switched to a new branch "{branch}"

**Окончание - мерж в девелоп:**
$ git fetch origin
$ git rebase origin/develop
Current branch {branch} is up to date.
$ git push origin {branch}
Рекомендация перед тем как делать rebase и пулреквест - сквош для всех коммитов. Делать это можно, например, reset до первого коммита и commit --ammend либо reset для всех и commit либо при interactive rebase это сделать

{branch} - mursik_номер таска