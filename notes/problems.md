# 문제 기록 (초안) — bakerydemo를 Wagtail 8.1 · Django 6 · Python 3.12로 올리기

**상태: 초안.** 무엇을 올릴지는 사용자가 고른다. 이 문서는 고르기 위한 재료이고, 코드는 고치지 않았다.
출처: `notes/gap.md`(근거 줄은 거기서 가져옴) · `notes/keep.md`(기능 이름) · `notes/request.md`(목표).

읽는 법
- **근거**는 `파일:줄`이다. 상세한 이유는 gap.md의 같은 번호(A·B)를 보라.
- **완료 상태**는 「이렇게 되면 풀렸다고 본다」이다.
- **직접 해 볼 확인**은 사용자가 손으로 하는 방법이다. 명령은 PowerShell 기준이고, 새 가상환경(Python 3.12)에서 돌린다고 가정한다.
- **얽힘**: 다른 문제와 함께 풀어야 하면 적었다. 아래 「얽힘 묶음」에도 모아 두었다.
- gap.md의 한계가 그대로 적용된다. **Wagtail 7·8의 변경은 확인하지 못했고**, 「확인 필요」는 판 번호를 추측하지 않았다는 뜻이다.

---

## 한눈에 보기

| 번호 | 문제 | 종류 | 얽힘 묶음 |
|---|---|---|---|
| P1 | Python 3.10/3.9 고정, Django·Wagtail 상한 | 막음 | 가 |
| P2 | 개발·공통 의존성(debug-toolbar · wagtailfontawesome)이 새 판과 충돌 | 막음 | 가 |
| P3 | 운영 의존성이 2019~2020년 판으로 고정 | 막음 | 가 |
| P4 | `wagtail.core` import 경로 | 막음 | 나 |
| P5 | 제거된 패널 클래스 | 막음 | 나 |
| P6 | 옛 마이그레이션(import · StreamField 형식) | 막음 | 나 · 다 |
| P7 | modeladmin 제거 | 막음 | 나 |
| P8 | StreamField 본문이 올린 뒤에도 같은가 | 기능 | 다 |
| P9 | DB의 페이지 · 이미지 · 부가 데이터 보존 | 기능 | 다 |
| P10 | 템플릿 변수 `self` (페이지 · 블록) | 기능 | 라 |
| P11 | 블로그 태그 목록 · 태그 필터 | 기능 | 나 |
| P12 | 검색 결과 · 검색어 기록 | 기능 | — |
| P13 | `/api/v2/` 응답 | 기능 | — |
| P14 | 문의 폼 | 기능 | 나 · 다 |
| P15 | 번역 페이지(en/de/ar) | 기능 | 다 |
| P16 | 매장 영업 상태 판정(시간대) | 기능 | — |
| P17 | 이미지 자르기(렌디션) | 기능 | — |
| P18 | 운영 저장소 설정(`STORAGES`) | 막음(운영) | 가 |
| P19 | 운영 검색 백엔드(Elasticsearch) | 막음(운영) | — |
| P20 | 배포 이미지 · 도구(Dockerfile 등) | 막음(운영) | 가 |

종류: **막음** = 기동·마이그레이션·설치가 실패 / **기능** = keep.md 기능이 깨지거나 달라질 수 있음 / **(운영)** = `settings/production.py`·배포 경로에서만 드러남.

## 얽힘 묶음 (함께 풀어야 하는 것)

- **가 · 설치 묶음** — P1 · P2 · P3 · P18 · P20. 의존성 판이 정해져야 Wagtail·Django가 어느 판인지 정해지고, 나머지가 그 판 기준으로 움직인다. P1을 먼저 정하지 않으면 다른 것은 기준이 없다.
- **나 · import 묶음** — P4 · P5 · P6 · P7 (+ P11 · P14). 하나만 고치면 `manage.py`가 여전히 안 뜬다. 앱 코드(P4·P5·P7)와 마이그레이션(P6)이 모두 새 경로여야 `check`가 통과한다. P11 · P14는 이 묶음이 끝나야 확인할 수 있다.
- **다 · 데이터 묶음** — P6 · P8 · P9 · P14 · P15. StreamField 변환(P8)은 마이그레이션 형식(P6) 위에서만 돌릴 수 있고, 변환 결과를 데이터(P9) · 번역(P15) · 폼 제출 내역(P14)으로 확인한다. DB 변환을 같이 설계해야 한다.
- **라 · 템플릿 묶음** — P10. 단독이지만 영향이 모든 화면이라, P8의 본문 확인과 같은 화면에서 같이 본다(블록 템플릿이 본문을 그린다).
- 독립: P12 · P13 · P16 · P17 · P19.

---

## 문제

### P1 · Python 3.10/3.9 고정, Django · Wagtail 상한
- **종류 / 얽힘**: 막음 / 가
- **영향 기능**: 전부(설치가 안 되면 아무 화면도 안 열린다)
- **근거**: `runtime.txt:1`(python-3.10.2) · `Dockerfile:1`(`python:3.9-slim`) · `requirements/base.txt:1`(`Django>=4.0,<4.1`) · `:3`(`wagtail>=2.16,<2.17`) · gap.md A1 · A2
- **완료 상태**: Python 3.12에서 새 가상환경에 `requirements`가 오류 없이 설치되고, `pip list`에 Django 6.x와 Wagtail 8.1이 보인다. 실행 환경 표기(`runtime.txt`, `Dockerfile`)도 3.12와 같다.
- **직접 해 볼 확인**: 새 가상환경 `py -3.12 -m venv .venv312` → `.venv312\Scripts\python -m pip install -r requirements\base.txt` → `.venv312\Scripts\python -m pip list` 에서 판 확인. `runtime.txt` · `Dockerfile`의 판 표기를 눈으로 대조.
- **막힌 것 / 결정 필요**: Wagtail 8.1이 지원하는 Django 범위를 모른다(확인 필요). 이 범위가 P2 · P3의 판 선택 기준이 된다.

### P2 · 개발·공통 의존성이 새 판과 충돌
- **종류 / 얽힘**: 막음 / 가
- **영향 기능**: 전부 (`urls.py:24`가 DEBUG와 무관하게 debug_toolbar를 import)
- **근거**: `requirements/base.txt:5`(`django-debug-toolbar>=3.2,<4`) · `:4`(`wagtailfontawesome<1.2`) · `settings/base.py:65-66,78` · `urls.py:5,24` · `templates/includes/head.html:30`(`{% load wagtailfontawesome %}`) · gap.md A10 · A11
- **완료 상태**: 두 패키지가 Django 6 · Wagtail 8.1에서 import되고 `manage.py check`가 통과한다. 쓰지 않기로 하면 설정 · URL · 템플릿 `load`에서 같이 빠져 있다.
- **직접 해 볼 확인**: 새 환경에서 `python manage.py check`. 홈(`/`)을 열어 아이콘(fontawesome)이 이전과 같이 보이는지 눈으로 비교. 운영 설정(`DJANGO_SETTINGS_MODULE=bakerydemo.settings.production`)으로도 `check` 실행.
- **막힌 것 / 결정 필요**: 두 패키지의 Django 6 지원판 존재 여부 확인 필요. 대체·제거는 사용자가 결정.

### P3 · 운영 의존성이 2019~2020년 판으로 고정
- **종류 / 얽힘**: 막음 / 가
- **영향 기능**: 운영 배포(Heroku · AWS · GCS 경로). 개발 서버에는 영향 없음
- **근거**: `requirements/production.txt:2`(`dj-database-url==0.4.1`) · `:3`(`psycopg2<3.0`) · `:4`(`whitenoise<5.1`) · `:5`(`boto3==1.9.189`) · `:6`(`google-cloud-storage==1.20.0`) · `:7`(`django-storages<1.9`) · `:8`(`botocore<1.13`) · `:1`(`uwsgi`) · gap.md A11
- **완료 상태**: `requirements\production.txt`가 Python 3.12 환경에 설치되고, 운영 설정으로 `manage.py check`가 통과한다.
- **직접 해 볼 확인**: 3.12 새 환경에서 `pip install -r requirements\production.txt` (오류 줄 확인) → `python -c "import boto3, storages, whitenoise, dj_database_url"`.
- **비고**: `psycopg2`와 `uwsgi`는 Windows에서 빌드가 안 될 수 있어 설치 실패가 코드 문제가 아닐 수 있다. 이 경우 Docker 안에서 확인해야 한다(P20).

### P4 · `wagtail.core` import 경로
- **종류 / 얽힘**: 막음 / 나 (P5 · P6 · P7과 함께)
- **영향 기능**: 전부
- **근거**: `urls.py:9` · `base/models.py:16-17` · `blog/models.py:14-15` · `breads/models.py:10-11` · `locations/models.py:9,11` · `base/blocks.py:3` · `search/views.py:5` · `base/templatetags/navigation_tags.py:3` · `base/management/commands/load_initial_data.py:8` · `settings/base.py:60`(`'wagtail.core'` 앱 이름) · gap.md A3
- **완료 상태**: 저장소에 `wagtail.core`라는 문자열이 코드 · 설정에 남아 있지 않고(마이그레이션은 P6), `manage.py check`가 앱 로딩 단계를 넘는다.
- **직접 해 볼 확인**: `Select-String -Path bakerydemo\*.py,bakerydemo\**\*.py -Pattern "wagtail\.core" -Exclude migrations` 결과가 비어 있는지. 이어 `python manage.py check`.
- **얽힘**: `INSTALLED_APPS`의 앱 이름(`settings/base.py:60`)도 바뀌어야 하며, 이는 P6 마이그레이션의 `dependencies`(`wagtailcore`)와 이름이 맞아야 한다.

### P5 · 제거된 패널 클래스
- **종류 / 얽힘**: 막음 / 나
- **영향 기능**: 관리자 화면에서 페이지 편집 전부 → 블로그 · 빵 · 매장 · 홈 · 문의 · 갤러리 · 일반 페이지의 내용 편집
- **근거**: import `base/models.py:8-14,19` · `blog/models.py:13,16,18` · `breads/models.py:7,14` · `locations/models.py:10,13`. 사용 `blog/models.py:38,82-83` · `base/models.py:60,129-130,253,261,265,320-322,356-357` 등. gap.md A4
- **완료 상태**: `ImageChooserPanel` · `StreamFieldPanel` · `SnippetChooserPanel` · `wagtail.admin.edit_handlers`가 코드에 없고, 관리자에서 각 페이지 유형의 편집 화면이 열려 저장된다.
- **직접 해 볼 확인**: `Select-String -Pattern "ImageChooserPanel|StreamFieldPanel|SnippetChooserPanel|edit_handlers"` 로 남은 줄 확인. 관리자(`/admin/`)에서 블로그 글 · 빵 · 매장 · 홈 · 문의 페이지 하나씩 열어 저장.
- **얽힘**: P4와 같은 파일을 건드리고, 하나만 고쳐서는 import가 풀리지 않는다.

### P6 · 옛 마이그레이션 (import · StreamField 형식)
- **종류 / 얽힘**: 막음 / 나 · 다
- **영향 기능**: 데이터(DB 생성 · 변환) 전부. 새 환경 구축(`migrate`) 불가
- **근거**: `wagtail.core.*` import — `base/migrations/0001_initial.py:8-9` · `0002_auto_20170329_0055.py:6-7` · `blog/migrations/0001_initial.py:10-11` · `0003_auto_20170329_0055.py:6-7` · `breads/migrations/0001_initial.py:8-9` · `locations/migrations/0001_initial.py:9-10` · `0003_auto_20170329_0055.py:6-7`. 옛 StreamField 형식 — `base/migrations/0001_initial.py:58,72,87,118` · `blog/migrations/0001_initial.py:33,46` · `breads/migrations/0001_initial.py:39`. 의존 `base/migrations/0001_initial.py:20`(`wagtailcore 0032`). gap.md A5 · A6
- **완료 상태**: (a) **빈 DB**에서 `migrate`가 끝까지 통과하고, (b) **현재 DB(`bakerydemodb`) 복사본**에서도 `migrate`가 통과하며, (c) `makemigrations --check`가 「변경 없음」이다.
- **직접 해 볼 확인**: 빈 DB로 `python manage.py migrate` → 복사본 DB로 같은 명령 → `python manage.py makemigrations --check --dry-run`. 두 경우 모두 오류 없는지.
- **결정 필요**: 옛 마이그레이션을 고쳐 쓸지, 새로 합칠지(squash) 정해야 한다. 기존 운영 DB가 있으면 이미 적용된 마이그레이션 이름을 유지해야 하는지 확인 필요(운영 DB가 있는지는 이 저장소에서 알 수 없다).
- **얽힘**: P4(앱 이름) · P8(StreamField 변환) · P9(데이터 보존)과 한 묶음이다. **DB 복사본으로만 시험하고, 원본 `bakerydemodb`는 먼저 복사해 둘 것.**

### P7 · modeladmin 제거
- **종류 / 얽힘**: 막음 / 나
- **영향 기능**: 관리자의 「Wagtail Bakery」 메뉴(빵 재료 · 종류 · 원산지 · People · 푸터 문구 편집). 사용자 화면에는 직접 영향 없음
- **근거**: `settings/base.py:57` · `base/wagtail_hooks.py:1-2,24-72` · gap.md A7
- **완료 상태**: 서버가 뜨고, 관리자에서 빵 재료 · 빵 종류 · 원산지 · People · 푸터 문구를 목록 → 추가 → 수정 → 저장 할 수 있다.
- **직접 해 볼 확인**: 관리자 왼쪽 메뉴에서 위 5종을 각각 열어 하나씩 수정 저장. 저장 후 빵 목록(`/breads/`)에서 원산지 · 종류가 보이는지 확인.
- **결정 필요**: 별도 패키지로 갈지, 스니펫 방식으로 옮길지. 8.1 호환판은 확인 필요.

### P8 · StreamField 본문이 올린 뒤에도 같은가
- **종류 / 얽힘**: 기능 / 다 (P6 · P9 · P10)
- **영향 기능**: 데이터(「본문(StreamField)이 있는 화면을 열면 올리기 전과 같이 나온다」) · 블로그 글 · 빵 · 매장 · 홈 · 일반 페이지 · 갤러리 · 문의 본문
- **근거**: `base/models.py:124,174,306,350` · `blog/models.py:70` · `breads/models.py:101` · `locations/models.py:142` (`BaseStreamBlock()`을 `use_json_field` 없이 지정) · `base/fixtures/bakerydemo.json`(`"body": "[{…"` 문자열로 저장) · gap.md B-데이터
- **완료 상태**: 올리기 전에 저장해 둔 화면과, 올린 뒤의 같은 화면의 본문(제목 · 문단 · 이미지 · 인용 · 임베드)이 같다. 관리자에서 본문을 열어도 블록이 그대로 보인다.
- **직접 해 볼 확인**: 올리기 **전**에 블로그 글 2개 · 빵 1개 · 매장 1개 · 홈의 본문 화면을 저장해 둔다(스크린샷이나 `Invoke-WebRequest` 로 HTML 저장). 올린 뒤 같은 주소를 열어 비교한다. 관리자에서 같은 페이지의 본문 블록 수도 센다.
- **얽힘**: DB 변환 방식은 P6 마이그레이션 설계에 달려 있고, 화면에서는 P10(블록 템플릿)을 거쳐 그려진다. 본문이 달라졌을 때 변환(P8)의 문제인지 렌더링(P10)의 문제인지 가르려면 관리자 편집 화면과 사용자 화면을 둘 다 봐야 한다.

### P9 · DB의 페이지 · 이미지 · 부가 데이터 보존
- **종류 / 얽힘**: 기능 / 다
- **영향 기능**: 데이터 전부(페이지 수 · 트리 · slug · 주소 · 이미지 · 태그 · 빵 원산지/종류/재료 · 영업시간 · 문의 제출 내역)
- **근거**: `settings/base.py:116-121`(SQLite `bakerydemodb`) · `base/migrations/0001_initial.py:20` · `base/management/commands/load_initial_data.py:19-44` · keep.md 「데이터」
- **완료 상태**: 올리기 전에 센 값과 같다 — 페이지 수 · 트리(부모-자식) · slug · 이미지 레코드 수 · 태그 수 · 빵 종류 · 영업시간 행 수 · 문의 제출 수.
- **직접 해 볼 확인**: 올리기 **전** DB 복사본에서 개수를 적어 둔다(`python manage.py shell` 에서 `Page.objects.count()`, `Image.objects.count()` 등). 올린 뒤 같은 줄을 실행해 비교. 트리는 관리자 「페이지」 탐색기에서 눈으로 대조.
- **얽힘**: P6의 마이그레이션이 통과해야 비교할 수 있다. **DB와 `media/`를 먼저 백업.**

### P10 · 템플릿 변수 `self` (페이지 · 블록)
- **종류 / 얽힘**: 기능 / 라
- **영향 기능**: 메뉴의 브레드크럼 · 문서 제목(`<title>`)과 설명 · 히어로 이미지(갤러리 · 블로그 글 · 매장) · 본문 블록(제목 · 이미지 · 인용 · 문단 · 임베드)
- **근거**: 페이지 `templates/base.html:7,12` · `includes/head.html:16-23` · `includes/header.html:27` · `base/gallery_page.html:5` · `blog/blog_page.html:6` · `locations/location_page.html:14` · `navigation_tags.py:97`(`context.get('self')`) / 블록 `templates/blocks/blockquote.html:3-4` · `heading_block.html:6-13` · `image_block.html:4-5` · `paragraph_block.html:1` · `embed_block.html:3` · gap.md B-템플릿
- **완료 상태**: 위 화면에서 브레드크럼 · `<title>` · 히어로 이미지 · 블록이 올리기 전과 같이 나온다. 하나라도 빈 값이면 미완.
- **직접 해 볼 확인**: 블로그 글(`/blog/…`)을 열어 ① 브레드크럼이 나오는지 ② 탭 제목이 글 제목인지 ③ 맨 위 히어로 이미지가 있는지 ④ 본문의 제목 · 이미지 블록이 나오는지. 매장 · 갤러리도 같이.
- **비고**: `self`가 현행판에서 계속 제공되는지 이 조사로는 확인하지 못했다(확인 필요). 빈 화면이 아니라 **조용히 비는** 위험이라 눈으로 비교해야 한다.

### P11 · 블로그 태그 목록 · 태그 필터
- **종류 / 얽힘**: 기능 / 나
- **영향 기능**: 블로그(태그 목록 · 태그 누르기 · 없는 태그 안내 · 글의 태그)
- **근거**: `blog/models.py:7,10,12,74,117-122,181-198` · `templates/blog/blog_index_page.html:19` · `templates/blog/blog_page.html:38` · gap.md B-블로그
- **완료 상태**: keep.md 블로그 5줄이 모두 같다 — 태그 목록 · 태그를 누르면 그 태그의 글만 + "Viewing all blog posts by …" · 없는 태그 주소로 가면 안내 + 목록 복귀.
- **직접 해 볼 확인**: 블로그 목록 → 태그(예: yeast) 클릭 → 글 목록과 문구 확인. 주소창에 `…/tags/없는태그/` 입력 → 안내 문구와 목록 복귀 확인.
- **얽힘**: P4 · P5 · P6이 끝나야 이 화면까지 도달한다. `RoutablePageMixin` · modelcluster · taggit 판은 P1 판 선택에 따른다.

### P12 · 검색 결과 · 검색어 기록
- **종류 / 얽힘**: 기능 / 독립
- **영향 기능**: 검색(맞는 글 · 빵 · 매장 · 쪽 나눔 · 검색어 기록)
- **근거**: `search/views.py:6,94-109` · `settings/base.py:44,179-184`(`search_promotions` · `backends.database`) · `blog/models.py:91-93` · `breads/models.py:143-145` · `locations/models.py:160-163` · gap.md B-검색
- **완료 상태**: 같은 낱말로 검색한 결과가 올리기 전과 **같은 항목 · 같은 건수**다(순서가 다르면 달라진 이유를 설명할 수 있어야 한다). 인덱스를 다시 만든 뒤에도 같다. 검색어 기록(`Query`)이 쌓인다.
- **직접 해 볼 확인**: 올리기 **전**에 낱말 3~4개(예: bread, chocolate, 매장 이름, 없는 낱말)의 `/search/?q=…` 결과 건수와 순서를 적어 둔다. 올린 뒤 `python manage.py update_index` 실행 후 같은 낱말로 비교. 관리자의 검색어 기록 화면에 낱말이 쌓이는지 확인.
- **비고**: `Query` · `search_promotions`가 8.1에 남아 있는지 확인 필요. 없으면 `views.py:106-109`와 앱 등록(`:44`)이 바뀌어야 하고, 이는 「검색어가 기록된다」 기능의 처리 결정이다.

### P13 · `/api/v2/` 응답
- **종류 / 얽힘**: 기능 / 독립 (P8 · P9가 같은 DB 위에서 영향)
- **영향 기능**: 외부 연동 API 7줄 전부(항목 이름 · `meta.total_count` · 상세 · 조건 · `detail_url`/`html_url` · images · documents)
- **근거**: `bakerydemo/api.py:1-3,12-14` · `urls.py:23` · `settings/base.py:55` · `settings/dev.py:8`(`BASE_URL`) · keep.md 「외부 연동 API」 · gap.md B-외부 연동 API
- **완료 상태**: 올리기 전에 저장해 둔 JSON과 올린 뒤 JSON이 **키 이름 · 값 · 순서 · 쪽 크기 · 주소 형식**까지 같다. 다른 점이 있으면 그 목록이 사용자에게 보고되어 있다.
- **직접 해 볼 확인**: 올리기 **전**에 `Invoke-WebRequest http://localhost:8000/api/v2/pages/ -OutFile before_pages.json`을 `pages/` · `pages/<id>/` · `images/` · `documents/` · `pages/?type=blog.BlogPage&fields=*` · `?order=-first_published_at` 로 저장. 올린 뒤 같은 명령으로 `after_…json`을 받아 `Compare-Object (Get-Content before…) (Get-Content after…)` 로 비교.
- **비고**: 응답 모양을 Wagtail이 정하므로 코드를 고쳐도 같게 만들 수 있는지는 미정이다. 달라질 때 어떻게 할지는 사용자 결정(받아들임 / 시리얼라이저로 맞춤).

### P14 · 문의 폼
- **종류 / 얽힘**: 기능 / 나 · 다
- **영향 기능**: 문의(입력칸 구성 · 감사 화면 · 제출 내용 저장)
- **근거**: `base/models.py:18,330-370` · `base/migrations/0005_formfield_clean_name.py` · `templates/base/form_page_landing.html:2,10` · gap.md B-문의
- **완료 상태**: 문의 화면의 입력칸이 이전과 같고, 보내면 감사 화면이 뜨고, 관리자의 폼 제출 목록에 새 제출과 **올리기 전의 기존 제출**이 모두 보인다.
- **직접 해 볼 확인**: 올리기 전 관리자 「폼」에서 제출 건수를 적는다. 올린 뒤 같은 건수인지 확인 → `/contact/`(실제 주소는 메뉴에서) 열어 입력칸 비교 → 제출 → 감사 문구 → 관리자 제출 목록에 새 항목 추가 확인.
- **비고(메일)**: `settings/dev.py:5` · `production.py:31`이 콘솔 메일 백엔드라 실제 메일은 현재도 나가지 않는다. 비교 대상에서 뺀다(「올리지 않은 줄」 참조).

### P15 · 번역 페이지(en/de/ar)
- **종류 / 얽힘**: 기능 / 다
- **영향 기능**: 데이터(「번역 페이지를 열면 번역본과 주소가 그대로다」)
- **근거**: `settings/base.py:56,59,189-195` · `base/fixtures/bakerydemo.json` · gap.md B-데이터
- **완료 상태**: 번역본이 있는 페이지의 주소가 같고 번역 내용이 열린다. 관리자의 로케일(언어) 목록이 같다.
- **직접 해 볼 확인**: 올리기 전에 de · ar 번역본이 있는 페이지 주소를 3개쯤 적어 둔다. 올린 뒤 같은 주소를 열어 본문 · 제목 · 주소를 비교. 관리자 「설정 → 로케일」 확인.
- **비고**: 번역 관련 설정 이름이 새 판에서 바뀌었는지 확인 필요.

### P16 · 매장 영업 상태 판정(시간대)
- **종류 / 얽힘**: 기능 / 독립
- **영향 기능**: 매장(영업 중 / 영업 종료 문구, 쉬는 날)
- **근거**: `locations/models.py:185-197`(`datetime.now()`, 시간대 없음) · `templates/locations/location_page.html:22-25` · `settings/base.py:148,154`(`TIME_ZONE='UTC'` · `USE_TZ=True`) · keep.md 매장 (주의)
- **완료 상태**: 같은 순간(같은 서버 시각)에 올리기 전 · 후의 문구가 같다. 판정이 서버 시간대에 따라 달라진다는 점이 확인되어 있고, 비교 시 서버 시각이 고정되어 있다.
- **직접 해 볼 확인**: 영업시간이 보이는 매장을 골라 (a) 영업시간 안, (b) 영업시간 밖, (c) 쉬는 날의 시각을 각각 정해 두고 같은 시각에 올리기 전 · 후를 열어 문구를 비교. 비교는 같은 PC · 같은 시간대에서 한다(Docker로 옮기면 시간대가 UTC일 수 있어 결과가 달라질 수 있다).
- **비고**: 코드는 깨지지 않고 **조용히 틀릴 수 있는 종류**라 따로 올렸다.

### P17 · 이미지 자르기(렌디션)
- **종류 / 얽힘**: 기능 / 독립
- **영향 기능**: 「이미지가 있는 화면을 열면 이미지가 같은 크기로 잘려 나온다」(히어로 1920x600 외 다수)
- **근거**: `templates/base/home_page.html:7,31,49` · `include/header-hero.html:4` · `tags/gallery.html:4` · `blocks/image_block.html:4` · `app.json:12`(렌디션 삭제) · gap.md B-템플릿
- **완료 상태**: 이미지가 있는 화면(홈 · 블로그 글 · 빵 · 매장 · 갤러리)의 이미지 크기와 잘린 모양이 올리기 전과 같다. 깨진 이미지가 없다.
- **직접 해 볼 확인**: 올리기 전에 홈 · 갤러리 · 블로그 글의 히어로와 썸네일을 저장(스크린샷). 올린 뒤 브라우저 개발자 도구의 요소 검사에서 `<img>`의 `width`/`height`를 비교하고, 이미지 주소가 404가 아닌지 확인. 렌디션 폴더(`media/images/`)를 지웠다 다시 만들게 하는 경우에도 같은지 본다.

### P18 · 운영 저장소 설정(`STORAGES`)
- **종류 / 얽힘**: 막음(운영) / 가
- **영향 기능**: 운영 배포에서 정적 파일(whitenoise 매니페스트) · 미디어(S3 / GCS) 저장. 개발 서버에는 영향 없음
- **근거**: `settings/production.py:92`(`STATICFILES_STORAGE`) · `:101,110`(`DEFAULT_FILE_STORAGE`) · gap.md A9
- **완료 상태**: 운영 설정으로 `collectstatic`이 통과하고, 업로드한 이미지가 설정한 저장소(로컬 / S3 / GCS)로 저장된다. 옛 설정 이름이 남아 있지 않다.
- **직접 해 볼 확인**: `DJANGO_SETTINGS_MODULE=bakerydemo.settings.production` 으로 `python manage.py collectstatic --noinput`. 관리자에서 이미지를 하나 올려 저장 위치(파일 · 버킷)에 생기는지 확인.
- **얽힘**: P3(whitenoise · storages 판)과 같이 정해야 한다.

### P19 · 운영 검색 백엔드(Elasticsearch)
- **종류 / 얽힘**: 막음(운영) / 독립
- **영향 기능**: 운영에서 `ELASTICSEARCH_ENDPOINT`를 쓸 때의 검색 전부(P12와 같은 기능, 다른 경로). 설정하지 않으면 개발과 같은 DB 검색
- **근거**: `settings/production.py:50-54` · `:51`(`RequestsHttpConnection`) · `:67-86`(AWS 서명) · `requirements/production.txt:1,9-10`(`elasticsearch==5.5.3`, `aws-requests-auth`) · `search/views.py:85-89` · gap.md A8
- **완료 상태**: 운영 설정으로 `check`가 통과하고, `ELASTICSEARCH_ENDPOINT`를 준 상태에서 `update_index` · 검색이 동작한다. 또는 그 경로를 쓰지 않기로 하고 코드에서 걷어냈다.
- **직접 해 볼 확인**: `ELASTICSEARCH_ENDPOINT`를 지정하고 운영 설정으로 `python manage.py check` → `update_index` → `/search/?q=bread`. (이 저장소에서 이 경로를 실제로 쓰는지는 알 수 없다 — 사용자가 알려 주면 우선순위가 정해진다.)

### P20 · 배포 이미지 · 도구
- **종류 / 얽힘**: 막음(운영) / 가
- **영향 기능**: Docker · Heroku · Vagrant · Travis로 올리는 경로
- **근거**: `Dockerfile:1,10-12,27-28,34-35`(베이스 이미지 · `libpcre3` · `mime-support` · `libjpeg62-turbo`) · `Procfile:2`(uwsgi) · `docker-entrypoint.sh` · `.travis.yml` · `vagrant/provision.sh:14` · gap.md A12
- **완료 상태**: `docker-compose up --build`가 끝까지 통과하고, 앱이 뜨고 migrate가 통과하고, `load_initial_data` 후 홈 화면이 열린다.
- **직접 해 볼 확인**: `docker-compose up --build` → 로그에서 `Running migrations`와 uwsgi 기동 확인 → `docker-compose run app /venv/bin/python /code/manage.py check`. (Docker가 설치돼 있어야 한다.)
- **비고**: 새 베이스 이미지(Debian)에서 `mime-support` · `libpcre3` 패키지명이 바뀌었을 수 있다(확인 필요).

---

## 올리지 않은 줄

gap.md의 줄 중 문제로 올리지 않은 것이다. 올리지 않은 이유를 한 줄씩 적는다. 다시 올리고 싶으면 사용자가 알려 달라.

| gap.md 줄 | 이유 |
|---|---|
| C `USE_L10N = True` (`settings/base.py:152`) | Django 5.0에서 제거되어 무시될 뿐 기동도 기능도 막지 않는다. 정리 대상으로만 둔다 |
| C `DEFAULT_AUTO_FIELD` (`settings/base.py:91`) | 문제가 아니라 **바꾸면 안 되는** 값에 대한 메모다 |
| C `django-dotenv` (`manage.py:5,9`) | 판 충돌이 확인되지 않았다. P1 설치 때 실제로 막히면 그때 올린다 |
| C `from __future__ import unicode_literals` (`blog/models.py:1`) | 무해한 낡은 줄이라 막지도 깨뜨리지도 않는다 |
| C 코드에 박힌 Google Maps 키 (`settings/base.py:176`) | 업그레이드와 무관한 보안 메모. 기능에도 영향 없다 |
| B 메뉴: ☰ 단추 · 404 화면 | 정적 JS/CSS · 템플릿뿐이라 Wagtail 판과 무관 |
| B 블로그: 목록 최신순 (`blog/models.py:172-174`) | 순수 ORM이라 위험 낮음. 동률 정렬만 P8·P13의 비교에서 같이 본다 |
| B 빵: 12개씩 · 없는 쪽수 (`breads/models.py:195-204`) | Django `Paginator`만 사용해서 위험 낮음 |
| B 매장: 주소 · 지도 (`locations/models.py:201-206`) | 외부 Google Maps 키와 좌표 문자열 분리일 뿐 판과 무관 |
| B 검색: 라벨 · 11개 이상 쪽 나눔 · 비공개 제외 | 모델명 비교 · Django `Paginator` · `.live()`라 위험 낮음(결과 건수 비교는 P12에서) |
| B 문의: 메일 발송 (`settings/dev.py:5` · `production.py:31`) | 현재도 콘솔 백엔드라 메일이 나가지 않는다. 올리기 전후 차이가 아니다 |
| B 문의: 폼 페이지 인트로 (`templates/base/form_page.html:11`) | `FormPage`에 `intro` 필드가 보이지 않는 **기존 문제**다. 업그레이드가 만든 문제가 아니라서 뺀다(올리기 전에도 같은 모습인지 P14에서 같이 보면 된다) |
| B 그 밖: 사이트맵 · 문서 링크 · 푸터 | 코드가 작고 판 의존이 거의 없다. 사이트맵은 `django.contrib.sitemaps`(`settings/base.py:74`) |
| B 그 밖: 홈 히어로 · 추천 콘텐츠 | 별도 문제 없이 P4 · P5 · P8 · P17에 이미 포함 |
| B 데이터: 초기 데이터 불러오기 (`load_initial_data.py`) | 개발용 명령이라 기능 목록(keep.md)에 없다. 새 환경 구축에 쓰는 만큼 P6 · P9 확인 때 같이 돌려 본다 |
| 위 문제에 이미 들어간 gap.md A3~A12 | 별도 줄이 아니라 P1~P20으로 옮겼다 |

---

## 이 문서를 쓰면서 확인하지 못한 것
- Wagtail 7 · 8의 릴리스 노트 — 「확인 필요」로 표시한 곳 전부.
- 실제 설치 · import · `check` · `migrate` 실행 결과. `.venv`에 패키지가 없어 정적 읽기만 했다.
- 운영 DB · 운영 검색 · 외부 저장소를 실제로 쓰는지 여부 (P3 · P18 · P19의 우선순위가 여기에 달렸다).
- keep.md가 말하는 「올리기 전 화면 · JSON」 기준 파일은 아직 저장돼 있지 않다. P8 · P9 · P13 · P16 · P17의 확인은 그것을 **먼저 저장해야** 할 수 있다.
