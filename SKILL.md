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

## Concept Definations
* `Post / Posts`: Markdown `*.md` files to write blog or documentation.
* `Register / Registers`: TypeScript `*.ts` files to define posts registries.

## Workflow
Because the workflow is long and complex, pseudocode is used below to illustrate it.
```py
def current_call(user_input):
    # 1. 检查暂存区的变更
    stage_area_info = get_stage_area_info()

    # 2. 中断未选
    if not stage_area_has_post_or_register_modified(stage_area_info):
        agent.say("要将翻译的 Post / Posts 或 Register 放到暂存区")
        return

    # 3. 确定修改范围
    target_scope = agent.think(stage_area_info)
    
    # 4. 确定生成语言类型
    if not (target_languages := user_input.target_languages):
        files = agent.read_project_files()
        target_languages = agent.think(files)

    # 5. 更新 `Register / Registers`
    if target_scope.registers:
        agent.write_file(target_scope.registers, target_languages)

    # 6. 更新 `Post / Posts`
    for post in target_scope.posts:
        extra_descriptions = []
        while True:
            agent.write_file(target_scope.post, target_languages, extra_descriptions)

            if not agent.get_user_comfirm("Code review pass?"):
                extra_descriptions.append(agent.get_user_input("Why did not it pass?"))
                continue

            break

    # 7. 验证编译是否通过
    agent.exec("pnpm build")

    # 7. 验证并汇报
    res = agent.exec("git --no-pager diff")
    report = agent.think(res)
    agent.say(report)
```

## Pseudocode Definations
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
        """弹出选择表单"""
        ...

    def get_user_comfirm(
            self,
            prompt: str,
            *options: str
    ):
        """弹出确定表单"""
        self.get_user_selects(prompt, "Yes", "No")

    def get_user_input(
            self,
            prompt: str
    ):
        """弹出输入框表单"""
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
    """暂存区至少要有 1 处 Post 或 register 被修改"""
    return agent.think(stdout)
```

## TIPs
### 5. 更新 `Register / Registers`
* 最小改动
* 遵循现有写法
### 6. 更新 `Post / Posts`
* 禁止省略内容
* 禁止概括内容
* 禁止添加原文没有依据的事实
* 保留文档结构、代码块、命令、标识符、URL、图片路径
* 保持术语、语气、和格式与原文及同目录的其他 Post 一致
