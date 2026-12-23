# driftnet for Antigravity

Let Antigravity search and read the links you saved with the [driftnet](https://driftnetapp.com) iPhone app.

[English](#english) | [繁體中文](#繁體中文) | [日本語](#日本語) | [한국어](#한국어) | [Español](#español)

## English

### What's included

- **MCP server** `driftnet`: driftnet's hosted server at `https://api.driftnetapp.com/mcp`. It uses Streamable HTTP and OAuth 2.1, so there is no API key to paste.
- **Skill** `driftnet`: tells the agent when to search your collection instead of the public web, and to answer with the title and URL.

| Tool | What it does |
| --- | --- |
| `search_collection` | Finds links by keyword in titles, summaries, snippets, tags and URLs. Every word has to match. |
| `get_item` | Returns one link's full index entry. It is not the text of the web page. |
| `list_recent` | Lists the most recently updated links. |
| `save_link` | Puts a link in your driftnet inbox. It needs write permission; see [Saving links](#saving-links). |

### Before you start

- You need the driftnet iPhone app with a **Lite plan or above**. See https://driftnetapp.com for availability and [pricing](https://driftnetapp.com/en/pricing/) for prices. The free plan cannot connect.
- This plugin searches the collection in the iPhone app. The open-source [desktop core](https://github.com/KevinChu1110/driftnet) is a separate product with its own local MCP server, and the two do not sync.

### Set up

1. In the driftnet app, open **Settings → AI access (remote MCP)** and tap **Turn on AI access**.
2. Install the plugin:

   ```bash
   agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
   ```

3. Start the sign-in. In the CLI, run `/plugin`, expand driftnet under **Installed**, and choose **Sign in**. In the Antigravity app, open **Plugins > Installed** and sign in to driftnet.
4. Your browser opens driftnet's authorization page. Check that it says the access goes to `antigravity.google`. The page also shows the name Google Antigravity, but driftnet does not verify names.
5. Back in the driftnet app, on the same settings page, tap **Create connection code**, then enter the code on the authorization page. Signing in there with Google or Facebook is not enough without a code. A code lasts 10 minutes, works once, and connects one assistant.
6. Read the permissions, then choose **Allow**.
7. If Antigravity asks for an authorization code, copy it from the browser page and paste it into Antigravity. This is not the connection code. The connection code goes only on driftnet's page, never into a chat.
8. Ask Antigravity to search your driftnet collection, for example "Find the article I saved in driftnet about MCP servers".

### Saving links

Antigravity decides which permissions it asks for, and this plugin cannot change that. If the authorization page lists only searching and reading, `save_link` does not work on that connection. Signing in again helps only if the page then lists saving links too. Until then, share the link to driftnet on your iPhone. When saving is allowed, the link waits in an inbox until you open the driftnet app.

### Privacy

- AI access is off by default. When you turn it on in the driftnet app, your iPhone uploads a readable index of your personal collection to driftnet's server: title, URL, summary, tags (including tags you typed), snippet and source.
- Your notes are never in the index and are never sent to the assistant. If you use sync, notes are uploaded with the rest of your collection, end-to-end encrypted, so the server cannot read them.
- When the assistant searches, the matching entries are sent to it and handled under its provider's policies. driftnet logs which assistant used which tool and when, not your queries or the results, and keeps that log for 90 days.
- Turning off AI access in the app deletes the index and any saved links not yet collected, and disconnects every assistant. Content an assistant has already received has to be deleted with that assistant.

More: [privacy policy](https://driftnetapp.com/en/privacy/).

### Update from 0.1.1 or earlier

The server moved from `https://driftnet-pro.vercel.app/mcp` to `https://api.driftnetapp.com/mcp`, and sign-ins made at the old address no longer work. Run the install command again; it replaces the old copy:

```bash
agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
```

Then sign in again with a new connection code (steps 3 to 7 above). If you added the old address to `mcp_config.json` yourself, remove that entry. Use the same command to get later versions.

### Troubleshooting

| What you see | What to do |
| --- | --- |
| Antigravity asks you to sign in again (`401`) | The connection ended, for example because AI access was turned off, a device was revoked, you recovered with your passphrase, or it was not used for 30 days. Check that AI access is on, then sign in again with a new connection code. |
| "That code didn't work." | Create a new code and enter it within 10 minutes. If it still fails, check that your plan is Lite or above. |
| "Confirm with the app" | You signed in on the web, but the connection code is still missing. Enter one from the app. |
| "Something's wrong with this connection request" | Close the page and start the sign-in again from Antigravity. |
| `AI access requires the Lite plan or above` | Upgrade in the driftnet app, then try again. |
| `The shared index is empty` | Open the driftnet app, check that AI access is on, let it finish uploading, then try again. |
| `No items in the shared index match` | Try fewer or different words. Links past your plan's index limit are not in the index. |
| `this connection does not have the mcp:write scope` | This connection can only search and read. See [Saving links](#saving-links). |
| `rate limit exceeded` | Wait a minute, then try again. |

Still stuck? See [support](https://driftnetapp.com/en/support/).

## 繁體中文

讓 Antigravity 搜尋、閱讀你用 [driftnet](https://driftnetapp.com) iPhone App 存下來的連結。

### 包含什麼

- **MCP 伺服器** `driftnet`：driftnet 代管的伺服器，網址是 `https://api.driftnetapp.com/mcp`，使用 Streamable HTTP 和 OAuth 2.1，不用貼 API key。
- **Skill** `driftnet`：告訴助理什麼時候該搜尋你的收藏，而不是上網找，回答時也要附上標題和網址。

| 工具 | 用途 |
| --- | --- |
| `search_collection` | 用關鍵字找連結，比對標題、摘要、片段、標籤和網址。每個詞都要符合。 |
| `get_item` | 取得一個連結的完整索引內容，不是網頁全文。 |
| `list_recent` | 列出最近更新的連結。 |
| `save_link` | 把連結放進你的 driftnet 收件匣。需要寫入權限，見[存連結](#存連結)。 |

### 開始之前

- 需要 driftnet iPhone App 和 **Lite 以上方案**。App 的取得方式見 https://driftnetapp.com ，價格見[定價頁](https://driftnetapp.com/pricing/)。免費方案不能連接。
- 這個外掛搜尋的是 iPhone App 裡的收藏。開源的[電腦版核心](https://github.com/KevinChu1110/driftnet)是另一個產品，有自己的本機 MCP 伺服器，兩邊不會同步。

### 設定步驟

1. 在 driftnet App 打開**設定 → AI 存取（遠端 MCP）**，按**開啟 AI 存取**。
2. 安裝外掛：

   ```bash
   agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
   ```

3. 開始登入。用 CLI 的話，執行 `/plugin`，在 **Installed** 展開 driftnet，選 **Sign in**。用 Antigravity App 的話，打開 **Plugins > Installed**，在 driftnet 登入。
4. 瀏覽器會打開 driftnet 的授權頁。先確認取得存取權的是 `antigravity.google`。頁面上也會寫 Google Antigravity，但那是對方自己填的名稱，driftnet 沒有查證。
5. 回到 driftnet App 的同一個設定頁，按**建立連線碼**，再把連線碼輸入授權頁。只在那一頁用 Google 或 Facebook 登入不夠，一定要有連線碼。連線碼 10 分鐘內有效，只能用一次，每個助理各要一組。
6. 看清楚頁面列出的權限，再按**允許**。
7. 如果 Antigravity 要你輸入 authorization code，從瀏覽器頁面複製，貼回 Antigravity。這和連線碼不同。連線碼只能輸入 driftnet 的授權頁，不要貼到對話裡。
8. 請 Antigravity 搜尋你的 driftnet 收藏，例如：幫我從 driftnet 收藏找之前存的那篇 MCP 文章。

### 存連結

Antigravity 會要求哪些權限，由它自己決定，這個外掛改不了。如果授權頁只列出搜尋和讀取，這個連接就不能用 `save_link`。除非重新登入時頁面也列出存連結，否則重新登入也沒有用。這種情況下，請直接在 iPhone 上把連結分享到 driftnet。如果可以存，連結會先放在收件匣，打開 driftnet App 才會收進收藏。

### 隱私

- AI 存取預設關閉。你在 driftnet App 開啟後，iPhone 會把個人收藏做成一份可讀的索引，上傳到 driftnet 伺服器，內容是標題、網址、摘要、標籤（包括你自己加的）、片段和來源。
- 筆記不會放進索引，也不會傳給助理。如果你有使用同步，筆記會跟其他收藏一起上傳，但經過端對端加密，伺服器讀不到。
- 助理搜尋時，符合的內容會傳給它，之後依該供應商的政策處理。driftnet 只記錄哪個助理在什麼時間用了什麼工具，不記你問了什麼，也不記搜尋結果，紀錄保留 90 天。
- 在 App 關閉 AI 存取，會刪除伺服器上的索引和還沒收下的連結，並中斷所有助理。助理已經收到的內容，要到該助理那邊刪除。

詳見[隱私政策](https://driftnetapp.com/privacy/)。

### 從 0.1.1 或更早的版本更新

伺服器已經從 `https://driftnet-pro.vercel.app/mcp` 搬到 `https://api.driftnetapp.com/mcp`，在舊網址登入過的連接都已失效。請再執行一次安裝指令，它會取代舊版：

```bash
agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
```

接著用新的連線碼重新登入（上面的步驟 3 到 7）。如果你自己在 `mcp_config.json` 加過舊網址，請移除那一筆。之後要更新版本，也是執行同一行指令。

### 疑難排解

| 看到什麼 | 怎麼做 |
| --- | --- |
| Antigravity 要你重新登入（`401`） | 連接已經失效，可能是關閉過 AI 存取、撤銷過裝置、用密碼短語復原過，或超過 30 天沒使用。確認 AI 存取是開的，再用新的連線碼登入。 |
| 這組連線碼無法使用 | 建立新的連線碼，10 分鐘內輸入。還是不行的話，確認方案是 Lite 以上。 |
| 請用 App 確認 | 你已經在網頁登入，但還缺連線碼。輸入 App 產生的連線碼。 |
| 這個連接要求有問題 | 關掉那一頁，回到 Antigravity 重新開始登入。 |
| `AI access requires the Lite plan or above` | 在 driftnet App 升級，再試一次。 |
| `The shared index is empty` | 打開 driftnet App，確認 AI 存取是開的，等它上傳完再試。 |
| `No items in the shared index match` | 換少一點或不同的關鍵字。超過方案索引上限的連結不在索引裡。 |
| `this connection does not have the mcp:write scope` | 這個連接只能搜尋和讀取，見[存連結](#存連結)。 |
| `rate limit exceeded` | 等一分鐘再試。 |

還是不行的話，請看[支援頁面](https://driftnetapp.com/support/)。

## 日本語

[driftnet](https://driftnetapp.com) の iPhone アプリに保存したリンクを、Antigravity から検索して読めるようにします。

### 含まれるもの

- **MCP サーバー** `driftnet`：driftnet が運用するサーバー `https://api.driftnetapp.com/mcp`。Streamable HTTP と OAuth 2.1 を使うため、API キーの貼り付けは不要です。
- **スキル** `driftnet`：ウェブではなくコレクションを検索すべき場面と、タイトルと URL を添えて答えることをエージェントに伝えます。

| ツール | 内容 |
| --- | --- |
| `search_collection` | タイトル、要約、抜粋、タグ、URL をキーワードで検索します。すべての語が一致する必要があります。 |
| `get_item` | リンク 1 件の索引の内容をすべて返します。ウェブページの本文ではありません。 |
| `list_recent` | 最近更新されたリンクを一覧表示します。 |
| `save_link` | リンクを driftnet の受信箱に入れます。書き込みの権限が必要です。[リンクの保存](#リンクの保存)を参照してください。 |

### 始める前に

- driftnet の iPhone アプリと **Lite 以上のプラン**が必要です。アプリの入手方法は https://driftnetapp.com 、価格は[料金ページ（英語）](https://driftnetapp.com/en/pricing/)をご覧ください。無料プランでは接続できません。
- このプラグインが検索するのは iPhone アプリのコレクションです。オープンソースの[デスクトップ版コア](https://github.com/KevinChu1110/driftnet)は別の製品で、専用のローカル MCP サーバーを持ち、両者は同期しません。

### 設定手順

1. driftnet アプリで**設定 → AIアクセス（リモートMCP）** を開き、**AIアクセスをオンにする**をタップします。
2. プラグインをインストールします：

   ```bash
   agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
   ```

3. サインインを始めます。CLI では `/plugin` を実行し、**Installed** の driftnet を展開して **Sign in** を選びます。Antigravity アプリでは **Plugins > Installed** を開き、driftnet にサインインします。
4. ブラウザで driftnet の認可ページが開きます。アクセス権を受け取る相手が `antigravity.google` であることを確認してください。Google Antigravity という名前も表示されますが、これは接続元が名乗っている名前で、driftnet は確認していません。
5. driftnet アプリの同じ設定画面に戻り、**接続コードを作成**をタップして、そのコードを認可ページに入力します。このページで Google や Facebook を使ってサインインするだけでは不十分で、必ずコードが必要です。コードの有効期間は 10 分、使えるのは 1 回だけで、アシスタントごとに 1 つ必要です。
6. 表示された権限を確認してから、**許可する**を選びます。
7. Antigravity に authorization code を求められたら、ブラウザのページからコピーして Antigravity に貼り付けます。これは接続コードとは別のものです。接続コードは driftnet のページにだけ入力し、チャットには貼り付けないでください。
8. Antigravity に driftnet のコレクションの検索を頼みます。例：driftnet に保存したリンクから MCP の記事を探して

### リンクの保存

どの権限を求めるかは Antigravity が決めるため、このプラグインでは変更できません。認可ページに検索と閲覧しか表示されない場合、その接続では `save_link` を使えません。サインインし直して解決するのは、ページにリンクの保存も表示された場合だけです。それまでは iPhone の共有機能で driftnet に保存してください。保存が許可されている場合、リンクは driftnet アプリを開くまで受信箱で待機します。

### プライバシー

- AI アクセスは初期設定でオフです。driftnet アプリでオンにすると、iPhone が個人のコレクションの読み取り可能な索引を driftnet のサーバーにアップロードします。内容はタイトル、URL、要約、タグ（自分で付けたものを含む）、抜粋、出典です。
- メモが索引に入ることはなく、アシスタントに送られることもありません。同期を使っている場合、メモはほかのコレクションと一緒にアップロードされますが、エンドツーエンドで暗号化されるため、サーバーは読めません。
- アシスタントが検索すると、一致した内容がアシスタントに送られ、その提供元のポリシーに従って扱われます。driftnet が記録するのは、どのアシスタントがいつどのツールを使ったかだけです。検索語や結果は記録しません。記録は 90 日間保存されます。
- アプリで AI アクセスをオフにすると、サーバー上の索引と未受信の保存リンクが削除され、すべてのアシスタントが切断されます。アシスタントがすでに受け取った内容は、そのアシスタント側で削除する必要があります。

詳しくは[プライバシーポリシー（英語）](https://driftnetapp.com/en/privacy/)をご覧ください。

### 0.1.1 以前からの更新

サーバーは `https://driftnet-pro.vercel.app/mcp` から `https://api.driftnetapp.com/mcp` に移りました。以前のアドレスでのサインインは無効です。インストールコマンドをもう一度実行すると、古い版が置き換わります：

```bash
agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
```

その後、新しい接続コードでサインインし直してください（上の手順 3〜7）。以前のアドレスを自分で `mcp_config.json` に追加していた場合は、その項目を削除してください。今後の更新も同じコマンドで行えます。

### トラブルシューティング

| 表示・症状 | 対処 |
| --- | --- |
| Antigravity が再サインインを求める（`401`） | 接続が終了しています。AI アクセスをオフにした、デバイスを取り消した、パスフレーズで復元した、30 日間使わなかった、などが原因です。AI アクセスがオンか確認し、新しい接続コードでサインインしてください。 |
| このコードは使用できません | 新しいコードを作成し、10 分以内に入力してください。それでも使えない場合は、プランが Lite 以上か確認してください。 |
| アプリで確認してください | ウェブでのサインインは済んでいますが、接続コードがまだです。アプリで作成したコードを入力してください。 |
| この接続リクエストに問題があります | ページを閉じ、Antigravity からサインインをやり直してください。 |
| `AI access requires the Lite plan or above` | driftnet アプリでアップグレードしてから、もう一度試してください。 |
| `The shared index is empty` | driftnet アプリを開いて AI アクセスがオンか確認し、アップロードが終わってから試してください。 |
| `No items in the shared index match` | 語を減らすか、別の語で試してください。プランの索引の上限を超えたリンクは索引に入りません。 |
| `this connection does not have the mcp:write scope` | この接続でできるのは検索と閲覧だけです。[リンクの保存](#リンクの保存)を参照してください。 |
| `rate limit exceeded` | 1 分待ってから、もう一度試してください。 |

解決しない場合は[サポート（英語）](https://driftnetapp.com/en/support/)をご覧ください。

## 한국어

[driftnet](https://driftnetapp.com) iPhone 앱에 저장한 링크를 Antigravity에서 검색하고 읽을 수 있게 합니다.

### 포함된 내용

- **MCP 서버** `driftnet`: driftnet이 운영하는 서버 `https://api.driftnetapp.com/mcp`입니다. Streamable HTTP와 OAuth 2.1을 사용하므로 API 키를 붙여 넣을 필요가 없습니다.
- **스킬** `driftnet`: 웹 대신 내 컬렉션을 검색해야 할 때와, 제목과 URL을 함께 답해야 한다는 점을 에이전트에게 알려 줍니다.

| 도구 | 기능 |
| --- | --- |
| `search_collection` | 제목, 요약, 발췌, 태그, URL에서 키워드로 링크를 찾습니다. 모든 단어가 일치해야 합니다. |
| `get_item` | 링크 하나의 색인 내용 전체를 가져옵니다. 웹페이지 본문은 아닙니다. |
| `list_recent` | 최근에 업데이트된 링크를 나열합니다. |
| `save_link` | 링크를 driftnet 받은편지함에 넣습니다. 쓰기 권한이 필요합니다. [링크 저장](#링크-저장)을 참고하세요. |

### 시작하기 전에

- driftnet iPhone 앱과 **Lite 이상 요금제**가 필요합니다. 앱 이용 방법은 https://driftnetapp.com 에서, 가격은 [요금 페이지(영어)](https://driftnetapp.com/en/pricing/)에서 확인하세요. 무료 요금제로는 연결할 수 없습니다.
- 이 플러그인은 iPhone 앱의 컬렉션을 검색합니다. 오픈 소스 [데스크톱 코어](https://github.com/KevinChu1110/driftnet)는 자체 로컬 MCP 서버가 있는 별도 제품이며, 둘은 동기화되지 않습니다.

### 설정 방법

1. driftnet 앱에서 **설정 → AI 액세스(원격 MCP)** 화면을 열고 **AI 액세스 켜기**를 누릅니다.
2. 플러그인을 설치합니다:

   ```bash
   agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
   ```

3. 로그인을 시작합니다. CLI에서는 `/plugin`을 실행하고 **Installed**에서 driftnet을 펼친 다음 **Sign in**을 선택합니다. Antigravity 앱에서는 **Plugins > Installed**를 열고 driftnet에 로그인합니다.
4. 브라우저에 driftnet 승인 페이지가 열립니다. 액세스 권한을 받는 곳이 `antigravity.google`인지 확인하세요. Google Antigravity라는 이름도 표시되지만, 연결하는 쪽이 스스로 붙인 이름이며 driftnet이 확인한 것이 아닙니다.
5. driftnet 앱의 같은 설정 화면으로 돌아가 **연결 코드 만들기**를 누르고, 그 코드를 승인 페이지에 입력합니다. 이 페이지에서 Google이나 Facebook으로 로그인하는 것만으로는 부족하며 반드시 코드가 있어야 합니다. 코드는 10분 동안 한 번만 쓸 수 있고, 어시스턴트마다 하나씩 필요합니다.
6. 표시된 권한을 확인한 다음 **허용**을 선택합니다.
7. Antigravity가 authorization code를 요구하면 브라우저 페이지에서 복사해 Antigravity에 붙여 넣습니다. 이것은 연결 코드와 다릅니다. 연결 코드는 driftnet 페이지에만 입력하고 대화창에는 붙여 넣지 마세요.
8. Antigravity에 driftnet 컬렉션 검색을 요청합니다. 예: driftnet에 저장한 MCP 글을 찾아 줘

### 링크 저장

어떤 권한을 요청할지는 Antigravity가 정하며, 이 플러그인으로는 바꿀 수 없습니다. 승인 페이지에 검색과 읽기만 표시되면 그 연결에서는 `save_link`를 쓸 수 없습니다. 다시 로그인하는 것은 페이지에 링크 저장도 표시될 때만 도움이 됩니다. 그전까지는 iPhone에서 링크를 driftnet으로 공유하세요. 저장이 허용된 경우 링크는 driftnet 앱을 열 때까지 받은편지함에서 기다립니다.

### 개인정보

- AI 액세스는 기본적으로 꺼져 있습니다. driftnet 앱에서 켜면 iPhone이 개인 컬렉션의 읽을 수 있는 색인을 driftnet 서버에 업로드합니다. 색인에는 제목, URL, 요약, 태그(직접 입력한 태그 포함), 발췌, 출처가 들어갑니다.
- 메모는 색인에 포함되지 않으며 어시스턴트에게 전송되지 않습니다. 동기화를 사용하면 메모도 나머지 컬렉션과 함께 업로드되지만, 종단간 암호화되어 서버가 읽을 수 없습니다.
- 어시스턴트가 검색하면 일치하는 항목이 어시스턴트로 전송되고 해당 제공업체의 정책에 따라 처리됩니다. driftnet은 어떤 어시스턴트가 언제 어떤 도구를 썼는지만 기록하고 검색어나 결과는 기록하지 않으며, 이 기록은 90일 동안 보관합니다.
- 앱에서 AI 액세스를 끄면 서버의 색인과 아직 받지 않은 저장 링크가 삭제되고 모든 어시스턴트의 연결이 끊깁니다. 어시스턴트가 이미 받은 내용은 해당 어시스턴트에서 삭제해야 합니다.

자세한 내용은 [개인정보 처리방침(영어)](https://driftnetapp.com/en/privacy/)을 참고하세요.

### 0.1.1 이하 버전에서 업데이트

서버가 `https://driftnet-pro.vercel.app/mcp`에서 `https://api.driftnetapp.com/mcp`로 옮겨졌으며, 이전 주소에서 한 로그인은 더 이상 유효하지 않습니다. 설치 명령을 다시 실행하면 이전 버전이 교체됩니다:

```bash
agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
```

그런 다음 새 연결 코드로 다시 로그인하세요(위의 3~7단계). 이전 주소를 `mcp_config.json`에 직접 추가했다면 그 항목을 삭제하세요. 이후 버전도 같은 명령으로 업데이트합니다.

### 문제 해결

| 표시되는 내용 | 해결 방법 |
| --- | --- |
| Antigravity가 다시 로그인하라고 함(`401`) | 연결이 끝났습니다. AI 액세스를 껐거나, 기기를 해지했거나, 암호 문구로 복구했거나, 30일 동안 사용하지 않은 경우입니다. AI 액세스가 켜져 있는지 확인하고 새 연결 코드로 다시 로그인하세요. |
| 이 코드를 사용할 수 없습니다 | 새 코드를 만들어 10분 안에 입력하세요. 그래도 안 되면 요금제가 Lite 이상인지 확인하세요. |
| 앱에서 확인하세요 | 웹 로그인은 되었지만 연결 코드가 아직 없습니다. 앱에서 만든 코드를 입력하세요. |
| 이 연결 요청에 문제가 있습니다 | 페이지를 닫고 Antigravity에서 로그인을 다시 시작하세요. |
| `AI access requires the Lite plan or above` | driftnet 앱에서 업그레이드한 뒤 다시 시도하세요. |
| `The shared index is empty` | driftnet 앱을 열어 AI 액세스가 켜져 있는지 확인하고, 업로드가 끝난 뒤 다시 시도하세요. |
| `No items in the shared index match` | 단어를 줄이거나 다른 단어로 시도하세요. 요금제의 색인 한도를 넘은 링크는 색인에 없습니다. |
| `this connection does not have the mcp:write scope` | 이 연결로는 검색과 읽기만 할 수 있습니다. [링크 저장](#링크-저장)을 참고하세요. |
| `rate limit exceeded` | 1분 뒤에 다시 시도하세요. |

그래도 해결되지 않으면 [지원 페이지(영어)](https://driftnetapp.com/en/support/)를 참고하세요.

## Español

Permite que Antigravity busque y lea los enlaces que guardaste con la app [driftnet](https://driftnetapp.com) para iPhone.

### Qué incluye

- **Servidor MCP** `driftnet`: el servidor alojado por driftnet, `https://api.driftnetapp.com/mcp`. Usa Streamable HTTP y OAuth 2.1, así que no hay que pegar ninguna clave de API.
- **Skill** `driftnet`: indica al agente cuándo buscar en tu colección en lugar de en la web, y que responda con el título y la URL.

| Herramienta | Qué hace |
| --- | --- |
| `search_collection` | Busca enlaces por palabras clave en títulos, resúmenes, fragmentos, etiquetas y URL. Tienen que coincidir todas las palabras. |
| `get_item` | Devuelve la entrada completa de un enlace en el índice. No es el texto de la página web. |
| `list_recent` | Muestra los enlaces actualizados más recientemente. |
| `save_link` | Deja un enlace en tu bandeja de entrada de driftnet. Necesita permiso de escritura; consulta [Guardar enlaces](#guardar-enlaces). |

### Antes de empezar

- Necesitas la app driftnet para iPhone con un plan **Lite o superior**. Consulta la disponibilidad en https://driftnetapp.com y los precios en la [página de precios (en inglés)](https://driftnetapp.com/en/pricing/). Con el plan gratuito no se puede conectar.
- Este plugin busca en la colección de la app para iPhone. El [núcleo de escritorio](https://github.com/KevinChu1110/driftnet) de código abierto es otro producto, con su propio servidor MCP local, y no se sincronizan entre sí.

### Configuración

1. En la app driftnet, abre **Ajustes → Acceso de IA (MCP remoto)** y toca **Activar el acceso de IA**.
2. Instala el plugin:

   ```bash
   agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
   ```

3. Inicia sesión. En la CLI, ejecuta `/plugin`, despliega driftnet en **Installed** y elige **Sign in**. En la app Antigravity, abre **Plugins > Installed** e inicia sesión en driftnet.
4. El navegador abre la página de autorización de driftnet. Comprueba que el acceso lo recibe `antigravity.google`. La página también muestra el nombre Google Antigravity, pero driftnet no comprueba los nombres.
5. Vuelve a la misma pantalla de ajustes de la app driftnet, toca **Crear código de conexión** e introduce el código en la página de autorización. Iniciar sesión allí con Google o Facebook no basta: hace falta un código. Dura 10 minutos, sirve una sola vez y conecta un solo asistente.
6. Lee los permisos y elige **Permitir**.
7. Si Antigravity te pide un authorization code, cópialo de la página del navegador y pégalo en Antigravity. No es el código de conexión. El código de conexión solo se introduce en la página de driftnet, nunca en un chat.
8. Pide a Antigravity que busque en tu colección de driftnet, por ejemplo: «Busca el artículo sobre servidores MCP que guardé en driftnet».

### Guardar enlaces

Antigravity decide qué permisos solicita, y este plugin no puede cambiarlo. Si la página de autorización solo muestra buscar y leer, `save_link` no funciona en esa conexión. Volver a iniciar sesión solo sirve si la página también muestra guardar enlaces. Mientras tanto, comparte el enlace con driftnet desde el iPhone. Cuando guardar está permitido, el enlace espera en una bandeja de entrada hasta que abras la app driftnet.

### Privacidad

- El acceso de IA está desactivado por defecto. Cuando lo activas en la app driftnet, el iPhone sube al servidor de driftnet un índice legible de tu colección personal: título, URL, resumen, etiquetas (también las que escribiste tú), fragmento y origen.
- Tus notas nunca están en el índice ni se envían al asistente. Si usas la sincronización, las notas se suben con el resto de la colección, cifradas de extremo a extremo, así que el servidor no puede leerlas.
- Cuando el asistente busca, recibe las entradas que coinciden, que se tratan según las políticas de su proveedor. driftnet registra qué asistente usó qué herramienta y cuándo, no tus búsquedas ni los resultados, y conserva ese registro 90 días.
- Al desactivar el acceso de IA en la app se eliminan el índice y los enlaces guardados que aún no se han recogido, y se desconectan todos los asistentes. Lo que un asistente ya haya recibido hay que eliminarlo en ese asistente.

Más información: [política de privacidad (en inglés)](https://driftnetapp.com/en/privacy/).

### Actualizar desde la 0.1.1 o anterior

El servidor pasó de `https://driftnet-pro.vercel.app/mcp` a `https://api.driftnetapp.com/mcp`, y las sesiones iniciadas en la dirección anterior ya no funcionan. Vuelve a ejecutar el comando de instalación; sustituye la copia anterior:

```bash
agy plugin install https://github.com/KevinChu1110/driftnet-antigravity-plugin
```

Después, inicia sesión de nuevo con otro código de conexión (pasos 3 a 7). Si añadiste la dirección anterior a `mcp_config.json` por tu cuenta, elimina esa entrada. Usa el mismo comando para obtener versiones posteriores.

### Solución de problemas

| Qué ves | Qué hacer |
| --- | --- |
| Antigravity te pide iniciar sesión otra vez (`401`) | La conexión terminó; por ejemplo, porque se desactivó el acceso de IA, se revocó un dispositivo, recuperaste la cuenta con tu frase de contraseña o pasaron 30 días sin uso. Comprueba que el acceso de IA está activado e inicia sesión con un código de conexión nuevo. |
| «Ese código no ha funcionado.» | Crea un código nuevo e introdúcelo antes de 10 minutos. Si sigue sin funcionar, comprueba que tu plan es Lite o superior. |
| «Confírmalo con la app» | Has iniciado sesión en la web, pero falta el código de conexión. Introduce uno creado en la app. |
| «Hay un problema con esta solicitud de conexión» | Cierra la página y vuelve a iniciar sesión desde Antigravity. |
| `AI access requires the Lite plan or above` | Mejora tu plan en la app driftnet e inténtalo de nuevo. |
| `The shared index is empty` | Abre la app driftnet, comprueba que el acceso de IA está activado, espera a que termine de subir e inténtalo de nuevo. |
| `No items in the shared index match` | Prueba con menos palabras o con otras. Los enlaces que superan el límite de índice de tu plan no están en el índice. |
| `this connection does not have the mcp:write scope` | Esta conexión solo puede buscar y leer. Consulta [Guardar enlaces](#guardar-enlaces). |
| `rate limit exceeded` | Espera un minuto e inténtalo de nuevo. |

¿Sigue sin funcionar? Consulta la [página de soporte (en inglés)](https://driftnetapp.com/en/support/).
