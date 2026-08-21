# Pretty Meals Skill

把美食、饮品和餐厅照片转换成保留真实现场的电影感编辑海报。

`$pretty-meals` 会先清理画面，再应用自适应餐饮电影滤镜和英文编辑排版：暖色高光、柔和深棕阴影、轻微光晕、主体局部清晰、背景分离，以及一个斜向上扬、半透明的英文主标题。标题、标签、手写艺术体小字和微型文案会从画面中可见的食物、饮品、光线、材质与人物痕迹出发，形成一套贴合现场氛围的完整文案。

## 来源与致谢

本项目修改自 [Zeejay0/gathered-scenes-zine-skill](https://github.com/Zeejay0/gathered-scenes-zine-skill)。感谢原作者 **Zeejay0** 提供创作思路、视觉方法和原始 Skill。

This project is a modified derivative of [Zeejay0/gathered-scenes-zine-skill](https://github.com/Zeejay0/gathered-scenes-zine-skill). Thank you to **Zeejay0** for the original visual method and Skill.

`skills/pretty-meals/` 目录中的内容均为明确标识的修改版本，并非原仓库的未修改副本。

## 主要修改

- 重命名为 `pretty-meals`，调用方式为 `$pretty-meals`。
- 默认加入适合食物与饮品的自适应电影滤镜。
- 使用斜向、半透明、窄体高对比衬线英文主标题，并配合具有明确语义分工的编辑小字。
- 主标题提炼场景的情绪核心；标签定位当下，手写小字补充独立的情绪余韵，描述与微型文案提供真实可见的场景依据。
- 避免通用餐饮口号、无意义词语堆砌、假品牌、假演职员、虚构日期、坐标和档案信息。
- 保留有意义的餐具、花、饮品、书籍、首饰和环境陈设。
- 强制去除纸巾、一次性餐巾纸和盛器外的食物残渣。
- 去除没有手势、纪念意义或叙事作用的局部人手/肢体。
- 去除耳机盒、充电器、线缆、遥控器等与餐桌氛围无关的突兀杂物。
- 生成结果不强制附加作者宣传、网站或水印；仓库内仍完整保留来源致谢与原许可证。

## 安装

将 Skill 目录复制到你的 Skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/pretty-meals ~/.codex/skills/
```

## 使用

上传一张美食、饮品或餐厅照片，然后输入：

```text
用 $pretty-meals 把这张照片做成电影感美食海报。
```

也可以添加具体要求，例如：

```text
用 $pretty-meals 处理这张照片，保留花瓶和餐具，清理纸巾、残渣和无关杂物，并让英文标题与所有小字贴合画面氛围。
```

## 目录

```text
skills/pretty-meals/
├── SKILL.md
├── agents/openai.yaml
└── assets/
```

## 许可

本项目沿用原仓库的 **Gathered Scenes Zine Personal Non-Commercial License**：仅限个人、非商业用途，必须免费分享并保留许可证、版权、来源署名和修改说明。任何商业、付费、受赞助、订阅制或代表组织的使用，均需事先获得 Zeejay0 的书面许可。完整条款见 [LICENSE](LICENSE)。
