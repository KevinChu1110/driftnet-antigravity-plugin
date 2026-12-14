# driftnet for Antigravity

Search, read, and save to your [driftnet](https://driftnetapp.com) collection of
saved links — the articles and posts you collected from group chats and the
web — without leaving Antigravity.

## What it does

This plugin bundles:

- **MCP server** `driftnet` — hosted remote Streamable HTTP endpoint
  `https://driftnet-pro.vercel.app/mcp`, OAuth 2.1 with dynamic client
  registration (no API key to paste; sign in in your browser).
- **Skill** `driftnet` — tells the agent when to search your collection
  instead of the public web, and how to present results with title + URL.

Tools: `search_collection`, `get_item`, `list_recent`, `save_link`
(read-mostly; `save_link` is the only write, and only on explicit request).

## Requirements — please read before installing

- **Paid subscription:** remote MCP access requires a driftnet **Lite or
  above** subscription (Lite US$1.99/month). **Subscriptions are not open
  yet** — driftnet is in development and the paid app has not launched, so
  sign-in will not grant access until launch. This listing is prepared ahead
  of launch.
- **AI access is opt-in:** nothing in your collection is readable by AI
  clients until you enable AI access in driftnet; it can be revoked at any
  time. Your private notes are never uploaded or exposed.
- Free-tier accounts are refused with an upgrade prompt.

## Example prompts

- "Find that article I saved about MCP servers"
- "What links did I save this week?"
- "Save this link to my driftnet collection"

## Privacy

Only the opt-in AI-access index/summary snippets needed for search and
reading leave your device; the collection itself stays end-to-end encrypted.
See https://driftnetapp.com for details.

## Languages / 多國語系

### 繁體中文 (zh-TW)

driftnet 是你在群組裡隨手存下來的連結收藏。這個擴充讓 AI 助理直接搜尋、閱讀你的收藏，不用再翻聊天紀錄。

安裝：`agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin`

需要 driftnet Lite 以上訂閱（US$1.99/月），訂閱尚未開放，App 還在開發中。AI 存取是 opt-in，預設關閉，隨時可撤銷；你的私人筆記不會上傳。

### 日本語 (ja)

driftnet は、グループチャットなどで保存したリンクのコレクションです。この拡張機能を使うと、AIアシスタントがあなたのコレクションを直接検索・閲覧できます。

インストール：`agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin`

Lite以上のdriftnetサブスクリプション（月額US$1.99）が必要です。サブスクリプションはまだ開始しておらず、アプリは開発中です。AIアクセスはオプトイン方式で初期状態はオフ、いつでも取り消せます。プライベートなメモがアップロードされることはありません。

### 한국어 (ko)

driftnet은 그룹 채팅 등에서 저장한 링크 모음입니다. 이 확장을 사용하면 AI 어시스턴트가 내 컬렉션을 직접 검색하고 읽을 수 있습니다.

설치: `agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin`

driftnet Lite 이상 구독(월 US$1.99)이 필요합니다. 구독은 아직 시작되지 않았고 앱은 개발 중입니다. AI 접근은 옵트인 방식이라 기본값은 꺼져 있으며 언제든 철회할 수 있습니다. 개인 메모는 업로드되지 않습니다.

### Español (es)

driftnet es tu colección de enlaces guardados desde chats grupales y la web. Con esta extensión, tu asistente de IA puede buscar y leer tu colección directamente.

Instalación: `agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin`

Necesitas una suscripción driftnet Lite o superior (US$1.99/mes). Las suscripciones aún no están abiertas y la app sigue en desarrollo. El acceso de la IA es opt-in, viene desactivado y puedes revocarlo cuando quieras; tus notas privadas nunca se suben.
