## Base for any nudny project/module

## How to:

1. Clone baseline module:
`git clone https://github.com/Kedan/nudny-baseline.git`

2. Change origin to uplift
`git remote rename origin uplift`

3. Change project/module dir name form nudny-baseline nudny-yournam

4. Edit CMakeLists.txt, lines from 9 to 14
Change:
```
set(MOD_NAME "nudny-baseline")
set(MOD_DESCRIPTION "Baseline for eny other project")
set(MOD_VERSION 0.0.1)
set(MOD_DIR "nudny/baseline")
set(MOD_ALIAS "nudny::baseline")
set(APP_NAME "nudny-baseline-app")
```
To:
```
set(MOD_NAME "nudny-ypourname")
set(MOD_DESCRIPTION "Baseline for eny other project")
set(MOD_VERSION 0.0.1)
set(MOD_DIR "nudny/ypourname")
set(MOD_ALIAS "nudny::ypourname")
set(APP_NAME "nudny-ypourname-app")
```
