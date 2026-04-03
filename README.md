# Design Resources

UI/UX 設計資源庫，整合 5 大開源設計系統，供 WordPress、Notion 及所有網頁設計使用。

## 收錄資源

| 資源 | 來源 | 授權 | 說明 |
|------|------|------|------|
| **ui-ux-pro-max** | [nextlevelbuilder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | 67 種 UI 風格、161 組色盤、57 組字體、99 條 UX 準則、BM25 搜尋引擎 |
| **impeccable** | [pbakaus](https://github.com/pbakaus/impeccable) | — | 20 個設計審核技能（/polish, /audit, /typeset 等） |
| **stitch-skills** | [google-labs-code](https://github.com/google-labs-code/stitch-skills) | Apache 2.0 | 設計系統生成、React 元件轉換、prompt 增強 |
| **web-interface-guidelines** | [vercel-labs](https://github.com/vercel-labs/web-interface-guidelines) | — | Web 設計與無障礙最佳實踐 |
| **agent-skills** | [vercel-labs](https://github.com/vercel-labs/agent-skills) | — | AI Agent 設計技能集 |

## 快速使用

```bash
# 產生完整設計系統推薦
python3 ui-ux-pro-max/src/ui-ux-pro-max/scripts/search.py "education community" --design-system -p "我的專案"

# 搜尋特定領域
python3 ui-ux-pro-max/src/ui-ux-pro-max/scripts/search.py "modern clean" --domain style
python3 ui-ux-pro-max/src/ui-ux-pro-max/scripts/search.py "education" --domain color
python3 ui-ux-pro-max/src/ui-ux-pro-max/scripts/search.py "elegant serif" --domain typography
```
