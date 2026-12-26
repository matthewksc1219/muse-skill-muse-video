# 影片前期策劃 Video Pre-Production

影片項目開拍／生成之前嘅策劃：創意方向、劇本大綱、分鏡、美術方向同交付清單，唔做實際生成。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手按入面嘅流程同把關規則做嘢，唔啱用嘅情況會講明，唔扮做到。

## 適用場景
- 幫我策劃一條產品演示影片，俾分鏡同美術方向。
- 需要可重複、講清限制嘅交付，而唔係一次過碰運氣。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/muse_video/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我策劃一條產品演示影片，俾分鏡同美術方向。」
- "Plan a 60-second brand video: concept, storyboard and art direction."

## 限制同安全邊界
- 只做策劃文件，唔做實際拍攝、生成或剪接；預算同排期係估算，要用戶確認先算數。
- 公開／上載逐次經用戶批准；唔抄襲他人素材 IP，素材先核授權。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 Jiang Yong Luo「影片前期策劃」 嘅用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Video pre-production planning: creative direction, script outline, storyboard, art direction and a handover checklist — planning only, no rendering.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Plan a 60-second brand video: concept, storyboard and art direction."

**Limits:** publishing always needs the user's approval; no copied characters, scripts or assets — check licences first. See `SKILL.md` for the full workflow and guardrails.

**License:** MIT. Original writing; concept source credited in `SKILL.md`, no copied text.
