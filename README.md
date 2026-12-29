# 精选目录 · jingxuan-catalog

本仓库维护人工精选和推荐榜单，供飞笺读取展示。所有条目均由维护者人工挑选，只收录作品链接和基本信息，不抓取、不镜像任何平台的热榜、排行榜或推荐流；播放和阅读始终在原平台进行，本仓库不存储作品内容。

## 格式

每个平台一个 JSON 文件，放在仓库根目录：`bilibili.json`、`douyin.json`、`books.json`、`youtube.json`、`tiktok.json`、`xhs.json`、`hongguo.json`、`comic.json`、`cctv.json`、`zhihu.json`、`ximalaya.json`。以后增加平台时，先约定文件名和平台标识，再接入读取端。

每个文件包含四个顶层字段：`schemaVersion`（固定为 `1`）、`updatedAt`（带时区的 ISO 8601 更新时间）、`categories`（分类名数组，按展示顺序排列）、`items`（作品数组）。

**作品在数组中的先后顺序就是展示顺序**，调整排名只需移动整条记录，不另填名次。每条记录必填 `platform`、`section`、`category`、`title`、`url`；选填 `author`、`description`、`cover`、`duration`。`section` 取 `featured`（人工精选）、`ranking`（维护者编排的推荐榜，不标成平台官方热榜）或 `drama`（仅哔哩哔哩短剧精选）；`category` 必须与 `categories` 中的一项完全一致。同一平台、同一栏目内的同一作品只保留一次。

链接使用打开原作的完整 HTTPS 详情页，删除跟踪参数、登录信息和临时签名；封面只填外部图片地址，没有稳定地址就省略。不提交短链接、播放流、下载地址、代理地址、Cookie、令牌、私人收藏或观看记录。

## 维护原则

- 只收录人工挑选的作品，推荐语为维护者自己撰写
- 不绕过登录、付费、会员和广告，不提供任何破解或盗版内容
- 失效链接及时下线；提交前检查 JSON 合法、分类引用完整、同栏目无重复、链接可打开，并更新 `updatedAt`
- 每个文件最多 2 MiB、2000 条记录

## 投诉与撤下

作品版权归原平台和作者所有，本仓库仅作目录索引。如权利方认为某条收录不妥，请提 Issue 说明作品和理由，核实后会及时移除该条目。
