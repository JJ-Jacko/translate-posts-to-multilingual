---
name: translate-posts-to-multilingual
description: >-
    Translate staged Markdown posts into the other locales supported by the project.
    Use when the user provides source posts and asks for localized versions
    for a blog or documentation repository that may use VitePress.
license: MIT
metadata:
    author: Jacko
---

# Translate Posts to Multilingual

## Concept Definitions
* `Post / Posts`: Markdown `*.md` files to write blog or documentation.
* `Register / Registers`: TypeScript `*.ts` files to define posts registries.

## Workflow
Because the workflow is long and complex, pseudocode is used below to illustrate it.
```py
def current_call(user_input):
    # 1. Inspect staged area changes
    stage_area_info = get_stage_area_info()

    # 2. Exit current call session when staged area empty
    if not stage_area_has_post_or_register_modified(stage_area_info):
        agent.say("Stage the Post / Posts or Register that need to be translated")
        return

    # 3. Determine modification scope
    target_scope = agent.think(stage_area_info)
    
    # 4. Determine generating languages types
    if not (target_languages := user_input.target_languages):
        files = agent.read_project_files()
        target_languages = agent.think(files)

    # 5. Write `Register / Registers`
    if target_scope.registers:
        agent.write_file(target_scope.registers, target_languages)

    # 6. Write `Post / Posts`
    for post in target_scope.posts:
        extra_descriptions = []
        while True:
            agent.write_file(target_scope.post, target_languages, extra_descriptions)

            if not agent.get_user_comfirm("Code review pass?"):
                extra_descriptions.append(agent.get_user_input("Why did not it pass?"))
                continue

            break

    # 7. Check whether build successful
    agent.exec("pnpm build")

    # 8. Verify and report
    res = agent.exec("git --no-pager diff")
    report = agent.think(res)
    agent.say(report)
```

## Pseudocode Definitions
```py
class Agent:
    def exec(command: str):
        ...
    
    def say(self, messge: str):
        ...

    def think(self, src):
        ...

    def read_project_files(self) -> str:
        ...

    def write_file(self, target):
        ...

    def get_user_selects(
            self,
            prompt: str,
            *options: str
    ):
        """Show a selection form"""
        ...

    def get_user_comfirm(
            self,
            prompt: str,
            *options: str
    ):
        """Show a confirmation form"""
        self.get_user_selects(prompt, "Yes", "No")

    def get_user_input(
            self,
            prompt: str
    ):
        """Show an input form"""
        ...
```
```py
def get_stage_area_info():
    return [
        agent.exec("git --no-pager status --short"),
        agent.exec("git --no-pager diff --staged --name-status"),
        agent.exec("git --no-pager diff --staged")
    ]
```
```py
def stage_area_has_post_or_register_modified(stdout):
    """The staged area must contain at least one modified Post or register"""
    return agent.think(stdout)
```

## TIPs
### 5. Write `Register / Registers`
* Make the smallest possible change
* Follow the existing conventions
### 6. Write `Post / Posts`
* Do not omit content
* Do not summarize content
* Do not add facts unsupported by the original text
* Preserve document structure, code blocks, commands, identifiers, URLs, and image paths
* Keep terminology, tone, and formatting consistent with the original text and other Posts in the same directory
