# 크롬 웹스토어 등록정보 초안

TapTap - Quick Search · 2026-09-04 작성 / 2026-12-26 갱신 (v1.5.0 — 노트·AI용 복사·백업, 검색 기록 기기 저장, 개인정보 탭 원고)

이 파일은 **확장 코드가 아니다.** 제출 ZIP 에 넣지 말 것.
스토어 대시보드에 붙여넣을 원고를 여기서 관리한다.

---

## ⚠ 먼저 알아야 할 것

**"짧은 설명"은 대시보드에서 못 고친다.** `_locales/<언어>/messages.json` 의
`appDesc` 가 그대로 올라간다 (v1.4.9 부터. manifest 의 `description` 은 `__MSG_appDesc__` 참조뿐).
바꾸려면 코드를 고치고 재제출해야 한다.

**등록정보 언어 = 패키지의 `_locales` 폴더 목록이다.** 대시보드는 여기 있는 언어만
언어 선택 메뉴에 띄운다. v1.4.8 까지는 `_locales` 가 없어서 영어 한 벌뿐이었다.
→ **v1.4.9 패키지를 먼저 올려야** 12개 언어 상세 설명을 붙여넣을 수 있다.

현재 게시된 등록정보(2026-12-26 스토어 페이지에서 확인):
- 버전 1.4.9 · 제목 `TapTap - Quick Search` · 사용자 53명 · 별점 5.0 (2개)
- 상세 설명은 이 파일의 옛 원고가 아니라 **더 짧게 다시 쓴 글**이 올라가 있다 → 아래 3번은 그 게시본을 바탕으로 고쳤다
- 🔒 항목과 PRIVACY 문단이 "설정은 기기에만 저장"이라고 되어 있다. 실제로는 크롬 동기화를 쓰므로 **틀린 문구** → 1.5.0 원고로 교체
- **독일어 페이지(`hl=de`)에 스페인어 본문이 나온다** → `store_listing/de.txt` 로 교체

---

## 1. 제목

```
TapTap - Quick Search
```

`manifest.json` 의 `name` 과 같다. 이미 코드에 반영돼 있다.

---

## 2. 짧은 설명 (132자 제한, `_locales/<언어>/messages.json` 의 `appDesc`)

> 아래 영어가 `_locales/en` 이다. 12개 언어 번역은 각 `messages.json` 이 정본 —
> 여기 복사하지 않는다 (두 곳에 두면 어긋난다).
> 2026-09-16 전면 교체: 엔진·기능 나열 대신 **"흐름을 끊지 않고 검색"** 을 앞세운 문장형.
> 엔진은 Google·ChatGPT 만 이름을 들고 나머지는 "등/and more" 로 묶었다 (Naver 없음).
> ms 는 **132자에 정확히 붙어 있어 여유 0자**. de 127 · fr 130 · id 129 도 빠듯하다.

**현재안** — 119자

```
Double-tap Shift to search instantly from any page. Switch between Google, ChatGPT and more without breaking your flow.
```

이전안 (v1.4.9 초안, 132자):
`Double-tap Shift to search from any page. Google, Naver, ChatGPT, Claude, Perplexity built in. Custom engines, themes, 13 languages.`

바꾸려면 `_locales/en/messages.json` 을 고치고, **나머지 12개 언어도** 132자 이내로 같이 고칠 것.

---

## 3. 상세 설명 (본문)

> **이 블록이 정본이다.** 대시보드 `설명*` 칸에 통째로 붙여넣는다.
> 아래 "고칠 때 규칙"을 먼저 읽을 것.

```
⚡ TapTap - Quick Search — Boost Your Browsing Speed

Stop switching tabs. Stop reaching for the address bar.

TapTap gives you instant search on any webpage with a simple keyboard shortcut, so you can stay focused and find what you need faster.

Press your shortcut → type → Enter. Done.


WHY YOU’LL LOVE IT

Small interruptions add up. TapTap removes the friction between seeing something and searching for it.

Whether you're researching, reading, studying, or working, you can search without breaking your flow or leaving the page you're on.


KEY FEATURES

⚡ Instant Search Overlay
Open TapTap on any webpage with a keyboard shortcut. No address bar, no extra clicks — just type and search.

🔍 Your Engines, Your Way
Popular search engines come ready to use. Add, edit, reorder, or customize your favorites and build the search setup that works for you.

📝 Auto-Fill Selected Text
Highlight text on any page and open TapTap. Your selection is filled in automatically for an instant lookup.

🤖 AI Search Ready
Use AI search tools alongside traditional search engines. You can also add any service that supports a search URL.

🖱️ Flexible Engine Switching
Switch between engines with the arrow keys or mouse wheel and choose the right source in seconds.

🕐 Search History
Recent searches appear as you type, making it easy to return to something you searched for earlier.

📒 Save What You Find
Press Note to save the selected part of a page, images included, with a link back to the source. Nothing selected? Save what you typed as a quick memo. Edit your notes later and sort them into folders.

📤 Copy for AI, Back Up Anytime
Copy your notes as Markdown with one click and paste them into ChatGPT, Claude, or any AI tool. Back up all your notes to a file and restore them whenever you need.

🎨 Full Theme Control
Choose from six themes, nine color palettes, and custom engine colors. TapTap can also follow your browser’s dark mode automatically.

⌨️ Custom Shortcut
Choose the shortcut that feels natural to you. Built-in conflict detection helps avoid clashes with browser shortcuts.

🌐 13 Languages Supported
English, Korean, Japanese, Chinese (Simplified), Chinese (Traditional), Spanish, French, German, Russian, Vietnamese, Malay, Thai, and Indonesian.

🔒 No Servers, No Tracking
TapTap has no servers, no analytics, and no tracking. Your search history and notes stay on your device.


CUSTOMIZATION

Open Settings from the TapTap popup to:
- Add, edit, and reorder search engines
- Choose a unique color for each engine
- Set your preferred shortcut
- Change the interface language

You can also choose directly from the popup whether search results open in the current tab or a new one.


PRIVACY

TapTap uses the storage permission to save your settings and search history. Search history and notes stay on your device. Settings are kept in Chrome, and if Chrome sync is on, they sync between your devices through your own Google account.

TapTap has no server, so nothing is sent to the developer. Your searches go directly to the search engine you choose. When you save a note, its images are downloaded from the sites that host them.

Source code:
github.com/hyrocket/quick-search-popup


SUPPORT

Found a bug? Want another search engine? Have an idea for TapTap?

Suggestions and feedback are always welcome:
github.com/hyrocket/quick-search-popup/issues
```

### ⚠ 고칠 때 규칙 — 도입부는 사양서가 아니라 후킹 카피다

**스토어 상세 설명의 첫 5줄은 사람을 끄는 문구여야 한다.**
사용자는 기능 목록을 읽으러 오지 않는다. *"이게 내 문제를 푸나"* 만
3초 안에 판단하고 나간다. 정확하지만 밋밋한 문장은 정확해서 실패한다.

지금 도입부가 하고 있는 일 — **이 구조를 건드리지 말 것**:
1. **문제 제기부터** — `Stop switching tabs. Stop clicking the address bar.`
   (명령형 2연타. 기능 소개보다 먼저 온다)
2. **해결을 한 문장으로** — `keeping you in the flow`
3. **쉽다는 증명** — `→ type → press Enter. Done.` (`Done.` 한 단어로 끊는다)
4. **감정 단락** — `WHY YOU'LL LOVE IT` 은 정보량이 0에 가깝지만
   *"매일 쌓이면 크다"* 를 납득시킨다. 지우고 싶어지는 단락이지만 지우지 말 것

**2026-09-06 에 실제로 겪은 실패:**
사실 검증에 치중해 도입부를 `Search the web without leaving the page you
are on.` 로 바꾼 초안을 냈다가 반려됐다. 사실은 다 맞았지만 후킹이 죽었다.

→ **규칙: 사실 오류는 고치되 도입부의 감정·리듬 구조는 손대지 않는다.**
  사실 수정은 `KEY FEATURES` 이하에서 한다.

**본문 안에서 제품명은 `TapTap` 만 쓴다.**
`TapTap - Quick Search` 를 문장 주어로 넣으면 하이픈 때문에 리듬이 끊긴다.
정식 명칭은 **헤드라인 한 곳**이 책임진다 (패키지 제목과 달라지면 심사에서 걸림).

### 이 원고에서 의도적으로 뺀 것

- **"open source" / MIT** — `LICENSE` 파일이 없다. 저장소는 공개(`private:false`)
  지만 라이선스가 없으면 법적으로 저작권 전부 보유 상태라 "open source" 는
  부정확하다. **`Source code:` 로 바꿔 링크만 남겼다** — 소스가 공개돼 있다는
  사실만 말하므로 정확하다.
  (`Open source` 라고 쓰고 싶으면 `LICENSE` 파일을 먼저 추가할 것)
- **버전 번호** — 스토어가 알아서 표시한다. 적으면 반드시 낡는다 (금지항목 17)

### v1.0.0 게시본에서 고친 사실 오류 (2026-09-06)

| 기존 | 실제 | 근거 |
|---|---|---|
| `9 preset color themes` | 테마 **6종** + 팔레트 **9종** | `content.js:20`, `content.js:262` — 둘을 한 숫자로 뭉뚱그리고 있었다 |
| `Toggle new tab mode` 가 설정 페이지 항목 | 그 스위치는 **팝업 하단** | `content.js:1410`. 설정 좌측 메뉴는 5개뿐 (`options.html:562`) |
| `13 Languages` 인데 나열은 12개 | `Chinese` 를 Simplified/Traditional 로 분리 | `options.js:100` |
| `a instant` | `an instant` | 원본 문법 오류 |
| `Popular search engines` (모호) | 기본 8개 + 추천 27개 | `content.js:322`, `options.js:904` |

### `SUPPORT` 링크는 GitHub Issues 다 (2026-09-06 재확정)

09-04 에 피드백 창구를 스토어 지원 탭으로 옮겼지만(`177a6e0`),
**Support 탭에는 자체 문의 폼이 없다.** 탭 본문은 한 문장뿐이고
대시보드의 "지원 URL" 을 그대로 링크한다 (2026-09-06 라이브 페이지에서 실측):

> For help with questions, suggestions, or problems,
> visit the developer's **support site**.  → [지원 URL 필드]

즉 지원 URL 을 비우면 탭이 가리킬 곳이 없다. 그리고 지원 URL 에 GitHub 을
넣는 이상 `About → /support → GitHub` 로 한 번 더 돌 뿐 장벽은 그대로다.

→ **본문에서 GitHub Issues 를 직접 링크한다.** 클릭이 한 번 줄어든다.

문구는 **버그만이 아니라 제안도 받는다**는 쪽으로 썼다.
사용자 27명 규모에서 진짜 문제는 중복 제보가 아니라 **아무도 말을 안 하는 것**이다.

### `NOTE` 문단은 뺀다 (2026-09-13 확정)

맨 끝 `NOTE` (chrome:// 에서는 안 뜬다)는 원고 최초 작성(`76ee0f1`, 09-04)
때부터 있던 문단이지만, **게시본에는 한 번도 올라간 적이 없다.**

빼는 이유: 남긴 근거는 "심사자가 `chrome://` 에서 눌러보고 반려할까 봐"였는데,
**사용자가 이 문단 없이 제출해 실제로 문제없이 통과했다.** 가정이 틀린 게 확인됐다.
원고에만 남겨두면 게시본·12개 번역본과 계속 어긋난다.

→ **다시 넣지 말 것.** 되살리려면 "빼서 반려됐다"는 실제 사례가 먼저 있어야 한다.
  (chrome:// 제약 자체는 `CLAUDE.md` 의 알려진 제약에 그대로 남아 있다)

### 저장 위치 문구 (2026-12-26, v1.5.0)

- **설정**은 `chrome.storage.sync` — 크롬 동기화를 켠 사용자는 본인 구글 계정으로 기기 사이를 오간다
- **검색 기록과 노트**는 기기에만 저장된다 (`storage.local`, IndexedDB)
- 노트를 저장할 때 이미지는 그 이미지가 있는 사이트에서 받는다. TapTap 서버는 없다
- "모든 설정은 기기에만 저장"이라고 다시 쓰지 말 것
- `🔒` 제목은 `Zero Data Collection` 에서 `No Servers, No Tracking` 으로 바꿨다.
  개인정보 탭에서 "웹사이트 콘텐츠"를 체크하면 스토어에 그 항목이 표시되므로 "수집 없음"과 충돌해 보인다

### 다국어 번역본 — `store_listing/<언어>.txt` (2026-09-11)

위 영어 정본의 12개 언어 번역. 대시보드에서 언어를 고른 뒤 해당 파일을 통째로 붙여넣는다.
파일명은 웹스토어 로케일 코드다: `ko ja zh_CN zh_TW es fr de ru vi ms th id`

- **정본은 영어다.** 영어를 고치면 12개 파일도 같이 고칠 것 (금지항목 16 의 About 과 같은 구조)
- 번역 기준은 **2026-12-26 에 확인한 1.4.9 게시본**이다. `📒`·`📤` 항목을 더하고 `🔒`·`PRIVACY` 를 고쳤으며 나머지 문장은 그대로다
- 독일어만 새로 썼다 (게시본에 독일어 본문이 없었다)
- 도입부는 직역이 아니라 언어별로 **2연타 명령형 → `Done.` 한 단어 끊기** 리듬을 살렸다
- 팝업 안의 실제 표기에 맞췄다: `설정`/`Settings`, `새 탭`/`New tab` 스위치 이름은 `content.js` 의 `settings`/`openNewTab` 번역과 같다.
  독일어는 설정 페이지처럼 `du`, 테마는 `Designs`
- 번역하지 않은 것: 제목 `TapTap - Quick Search`, 엔진명, URL, `Shift`/`Enter`, 권한명 `storage`
- 짧은 설명(Overview 첫 줄)은 여기 없다 — `_locales/<언어>/messages.json` 에 있다 (위 2번)

---

## 개인정보 보호 관행 탭 (v1.5.0)

대시보드의 Privacy practices 탭에 붙여넣는다.

**Single purpose description**

```
TapTap has one purpose: to let you look something up and keep what you find while reading a web page, without leaving that page. A keyboard shortcut opens a small search box over the current page and sends the query to the search engine the user picked. The Note button in the same box saves the part of the page the user selected, or the text they typed, so they can return to it later.
```

**storage justification**

```
Saves the user's settings (search engines, theme, shortcut, language) with chrome.storage.sync, and recent searches and note options with chrome.storage.local. It is also used to pass the "open on this page" click from the toolbar popup to the current tab. Nothing is sent to the developer.
```

**Host permission justification** (`<all_urls>`)

```
1. The search box must open from a keyboard shortcut on whatever page the user is reading, so the content script has to run on all sites. It listens for the shortcut and, when the box opens, reads the current text selection to fill in the search field.
2. When the user presses the Note button, the selected part of the page is saved on the device. The extension downloads the images in that selection from the sites that host them, so the note can be viewed offline. Those images can be on any domain, which is why access cannot be limited to specific sites.
The extension does not save page content unless the user presses the Note button, and it never sends page content to the developer.
```

**Remote code**: `No, I am not using remote code`

**Data usage**

- [x] **Website content** 를 체크한다. 노트가 사용자가 고른 글·이미지·링크와 페이지 주소를 저장한다.
  기기에만 저장해도 신고 대상이다 — 구글 [User Data FAQ](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq)
  3번(로컬 저장도 공개해야 함)과 2번(웹페이지 내용 클리핑은 "handle" 에 해당)
- 나머지 항목은 이번 변경으로 새로 체크할 이유가 없다. **이미 체크된 항목이 있으면 끄지 말고 먼저 확인할 것**
  ("Web history" 는 방문 목록을 뜻한다. TapTap 은 방문 목록을 만들지 않고, 저장한 노트의 원본 주소만 남긴다)
- 아래 세 가지 확인란은 모두 사실이다: 승인된 용도 외에 제3자에게 판매·전송하지 않음 /
  단일 목적과 무관한 용도로 쓰지 않음 / 신용도 판단·대출에 쓰지 않음

**Privacy policy URL**: `https://hyrocket.github.io/quick-search-popup/privacy.html`

---

## 4. 같이 손봐야 할 것

- [ ] **스크린샷** — 구 이름과 구 설정 페이지가 찍혀 있다. 다시 찍을 것
      (특히 Preview 탭이 없어졌고 좌측 메뉴가 5개로 줄었다)
- [ ] **프로모 타일** — 이름이 박혀 있으면 교체. 새로 만들 시간이 없으면 **삭제**
      (필수 아님. 틀린 이름이 박힌 타일을 남기는 것보다 아이콘만 나오는 편이 낫다)
- [~] **아이콘 — 이번 제출에서는 건드리지 않는다** (2026-09-06 결정)
      실측: 캔버스 128×128 정사각형 ✅ / 그래픽 120×120 / 투명 여백 사방 4px.
      권장은 그래픽 96×96 + 여백 16px 이지만 **권장이지 필수가 아니고**,
      지금 이 아이콘 그대로 v1.0.0 이 심사를 통과해 게시돼 있다.
      원형일 필요도 없다 — 크롬 웹스토어는 아이콘을 마스킹하지 않는다.
      아이콘은 **패키지 안에서 오므로**(`manifest.json` 의 `icons`) 바꾸려면
      PNG 4개 재작업 + ZIP 재생성이 필요하다. 이번엔 얻는 게 없다.
      → **아이콘 개선 + 홍보 영상은 다음 릴리스에서 함께 낸다**
- [ ] 카테고리는 `Functionality & UI` 유지
- [ ] **지원 URL — 비워둘 것.** 09-04 항목 14 에서 피드백 창구를 **스토어 지원 탭**
      으로 옮겼다. 여기에 GitHub 을 넣으면 "지원" 클릭이 다시 GitHub 으로 가서
      그 결정이 무효가 된다. 비우면 스토어가 자체 지원 탭을 쓴다.
      (`docs`/`privacy` 의 문의처를 GitHub 으로 남긴 건 독자가 개발자라서다 — 여기와 다름)
- [ ] 개인정보처리방침 URL: `https://hyrocket.github.io/quick-search-popup/privacy.html`

---

## 5. 제출 체크리스트 (v1.5.0)

- [ ] `submit-v1.5.0.zip` 업로드 (대시보드에 버전 1.5.0 으로 보이는지)
- [ ] 영어 상세 설명은 위 3번 블록, 나머지 12개 언어는 `store_listing/<언어>.txt`
- [ ] 독일어 칸에 스페인어가 아니라 `de.txt` 가 들어갔는지
- [ ] 개인정보 탭: 단일 목적, 권한 사유 2개, 원격 코드 없음, Website content
- [ ] 개인정보처리방침 페이지에 검색 기록·노트 내용이 보이는지
- [ ] 제목/설명/스크린샷이 서로 같은 이름을 쓰는지 (심사에서 어긋나면 반려)
