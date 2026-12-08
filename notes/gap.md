# 업그레이드 갭 표 — Wagtail 2.16 · Django 4.0 · Python 3.10 → Wagtail 8.1 · Django 6 · Python 3.12

조사만 했고 코드는 고치지 않았다. 근거는 `파일:줄`이다.
기준 문서: `notes/keep.md`(유지할 기능), `notes/request.md`.

> **확인 한계 (먼저 읽을 것)**
> - 현재 판은 `requirements/base.txt:1,3`의 `Django>=4.0,<4.1`, `wagtail>=2.16,<2.17`이고, 런타임은 `runtime.txt:1`(3.10.2), `Dockerfile:1`(3.9)이다.
> - 아래 「바뀐 점」은 Wagtail 2.x→6.x대에서 알려진 제거·변경 이력 기준이다. **Wagtail 7·8 릴리스 노트는 이 조사에서 확인하지 못했다.**
> - 그래서 「요구 판 범위」 칸에서 숫자가 없는 것은 「8.1 · Django 6 지원을 PyPI 분류자나 릴리스 노트로 확인 필요」라는 뜻이다. 숫자를 추측해 적지 않았다.
> - `.venv`에는 패키지가 설치돼 있지 않아 실제로 import해 보는 확인은 하지 못했다. 전부 정적 읽기 결과다.

---

## A. 올리기를 막는 것 (올리면 기동·마이그레이션 자체가 실패)

| # | 막는 것 | 근거 (파일:줄) | 왜 막히나 | 요구 판 범위 |
|---|---|---|---|---|
| A1 | Python 3.10/3.9로 고정 | `runtime.txt:1` · `Dockerfile:1` | Django 6은 Python 3.12 이상 필요. 3.10에서는 설치 불가 | Python ≥3.12 (Django 6 요구) |
| A2 | Django 4.0 / Wagtail 2.16 상한 고정 | `requirements/base.txt:1` · `:3` | 상한이 `<4.1`, `<2.17`이라 pip가 새 판을 거부 | Django 6.x · Wagtail 8.1 (8.1의 Django 지원 범위 확인 필요) |
| A3 | `wagtail.core` import 전부 | `urls.py:9` · `base/models.py:16-17` · `blog/models.py:14-15` · `breads/models.py:10-11` · `locations/models.py:9,11` · `base/blocks.py:3` · `search/views.py:5` · `base/templatetags/navigation_tags.py:3` · `load_initial_data.py:8` | `wagtail.core`는 Wagtail 4.0에서 `wagtail`로 옮겨졌고 이후 제거됨. ImportError로 `manage.py`도 못 뜬다 | Wagtail 8.1: `wagtail.models` · `wagtail.fields` · `wagtail.blocks` |
| A4 | `wagtail.admin.edit_handlers` · `ImageChooserPanel` · `StreamFieldPanel` · `SnippetChooserPanel` | `base/models.py:8-14,19` · `blog/models.py:13,16,18` · `breads/models.py:7,14` · `locations/models.py:10,13` (사용: `blog/models.py:38,82-83` · `base/models.py:60,129-130,253,261,265,320-322,356-357`) | 2.x에서 deprecated 후 Wagtail 5.0에서 제거됨. 패널은 `wagtail.admin.panels.FieldPanel` 하나로 통합 | Wagtail 8.1: `wagtail.admin.panels` |
| A5 | **옛 마이그레이션이 `wagtail.core.*`를 import** | `base/migrations/0001_initial.py:8-9` · `0002_auto_20170329_0055.py:6-7` · `blog/migrations/0001_initial.py:10-11` · `0003_auto_20170329_0055.py:6-7` · `breads/migrations/0001_initial.py:8-9` · `locations/migrations/0001_initial.py:9-10` · `0003_auto_20170329_0055.py:6-7` | A3과 같은 이유로 마이그레이션 로드가 실패한다. 마이그레이션은 앱 코드를 고쳐도 같이 안 고쳐진다 | 기존 파일 수정 또는 재작성(squash) 필요 |
| A6 | 마이그레이션의 StreamField 정의가 옛 형식(블록 튜플 목록) | `base/migrations/0001_initial.py:58,72,87,118` · `blog/migrations/0001_initial.py:33,46` · `breads/migrations/0001_initial.py:39` | StreamField에 튜플 목록을 넘기는 방식은 Wagtail 6.0에서 제거됨 | Wagtail 6+ 형식(블록 인스턴스, `block_lookup`) |
| A7 | `wagtail.contrib.modeladmin` | `settings/base.py:57` · `base/wagtail_hooks.py:1-2,24-72` | modeladmin은 Wagtail 6.0에서 코어에서 빠져 별도 패키지가 됨. 설치 앱 목록에 둔 채로는 `check` 실패 | 별도 패키지 `wagtail-modeladmin` 또는 스니펫 뷰셋으로 이전 (8.1 호환판 확인 필요) |
| A8 | `wagtail.search.backends.elasticsearch5` | `settings/production.py:54` · `:51`(`RequestsHttpConnection`) · `requirements/production.txt:1`(`elasticsearch==5.5.3`) | ES5 백엔드는 Wagtail 4.0에서 제거됨. `elasticsearch==5.5.3` 클라이언트도 새 ES와 안 맞는다 (운영에서 `ELASTICSEARCH_ENDPOINT`를 쓸 때만 발현) | Wagtail 8.1이 지원하는 ES/OpenSearch 백엔드와 클라이언트 판 확인 필요 |
| A9 | `STATICFILES_STORAGE` · `DEFAULT_FILE_STORAGE` | `settings/production.py:92,101,110` | Django 5.1에서 제거됨. 설정이 무시되어 whitenoise 매니페스트와 S3/GCS 미디어 저장이 조용히 꺼진다 | Django 6: `STORAGES` 딕셔너리 |
| A10 | `django-debug-toolbar>=3.2,<4`가 무조건 켜져 있음 | `requirements/base.txt:5` · `settings/base.py:66,78` · `urls.py:5,24` | 상한 `<4`가 Django 6 지원 판과 충돌. 게다가 `urls.py:24`는 DEBUG와 무관하게 import하므로 없으면 운영도 죽는다 | Django 6을 지원하는 판 (확인 필요) |
| A11 | 낡은 하위 패키지 고정 | `requirements/base.txt:4` `wagtailfontawesome<1.2` · `production.txt:3` `psycopg2<3.0` · `:4` `whitenoise<5.1` · `:5` `boto3==1.9.189` · `:6` `google-cloud-storage==1.20.0` · `:7` `django-storages<1.9` · `:8` `botocore<1.13` · `:2` `dj-database-url==0.4.1` | 전부 2019~2020년 판. Python 3.12(옛 `six`·`distutils` 의존)와 Django 6에서 설치·import가 깨질 가능성이 크다. 특히 boto3/botocore 1.9~1.12, google-cloud-storage 1.20은 3.12에서 쓸 수 없다고 보는 게 안전 | 각 패키지의 3.12 · Django 6 지원판으로 재고정 (판 번호는 확인 필요) |
| A12 | 배포 이미지·도구 | `Dockerfile:10,12`(`libpcre3`, `mime-support`) · `:11` `libjpeg62-turbo` · `Procfile:2`(uwsgi) · `.travis.yml` · `vagrant/provision.sh:14` | `python:3.9-slim` 기반이라 3.12로 올리면 베이스 Debian이 바뀐다. 새 Debian에서는 `mime-support`·`libpcre3` 패키지가 없을 수 있다 | `python:3.12-slim` + 패키지명 재확인 |

---

## B. 올리면 깨질 수 있는 기능 (keep.md 기능마다 위험 평가)

위험: **높음** = 코드가 바뀌어야 동작, **중간** = 동작은 하지만 결과가 달라질 수 있음, **낮음** = 영향 가능성 작음.
「근거」는 그 기능을 만드는 코드이고, 「깨지는 이유」는 위 A번 또는 별도 설명이다.

### 메뉴

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 로고 → 홈 / 상단 메뉴 | 중간 | `templatetags/navigation_tags.py:28-33,56-71` · `templates/tags/top_menu.html:7` | A3으로 import 실패하면 전부 불능. 고친 뒤에도 `Site.find_for_request`·`pageurl` 동작은 같은지 확인 필요 |
| ☰ 단추 | 낮음 | `templates/includes/header.html` · `static/js` | 정적 JS/CSS라 Wagtail 판과 무관 |
| 브레드크럼 | **높음** | `navigation_tags.py:95-107` (`context.get('self')`) | 템플릿 변수 `self` 의존(아래 B-템플릿). 없으면 브레드크럼이 조용히 비게 된다 |
| 404 화면 | 낮음 | `templates/404.html` · `urls.py:46-49` | 디버그 전용 라우트 `test404`는 그대로 |

### 블로그

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 목록: `date_published` 최신순 | 낮음 | `blog/models.py:172-174` | 순수 ORM. 단 `date_published` 동률·NULL 정렬은 DB 따라 다를 수 있어 비교 대상 |
| 태그 목록 · 태그 필터 | **높음** | `blog/models.py:7,10,74,181-198` · `:117-122`(`get_tags`가 URL을 직접 조립) | `RoutablePageMixin`·`@route`·`ClusterTaggableManager`는 django-modelcluster/taggit 판에 종속. A3·A4로 먼저 막힘. `taggit.models.Tag`가 현행판에서 같은지 확인 필요 |
| 없는 태그 → 안내 + 목록 복귀 | 중간 | `blog/models.py:186-191` (`messages` + `redirect(self.url)`) | 메시지 프레임워크는 Django 쪽. `self.url`이 번역(`WAGTAIL_I18N_ENABLED`) 환경에서 달라질 수 있음 |
| 글 상세: 본문 · 작성자 · 태그 | **높음** | `blog/models.py:70-72,95-109` · `templates/blog/blog_page.html:6,20,38` | StreamField 본문(A6) + `{% image self.image %}` |

### 빵

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 원산지 · 종류 | 중간 | `breads/models.py:15-80,123,129-130` | `register_snippet` 데코레이터는 현행에서도 있으나, 스니펫 등록 방식이 뷰셋 중심으로 바뀜. FK 동작 자체는 유지 |
| 12개씩 · 없는 쪽수 처리 | 낮음 | `breads/models.py:195-204` | Django `Paginator`만 사용 |
| 빵 상세: 재료 · 이미지 · 본문 | **높음** | `breads/models.py:123,127-133` (`ParentalManyToManyField` + `CheckboxSelectMultiple`) · `templates/breads/bread_page.html:13,29` | A4·A6 + modelcluster 판 |

### 매장

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 요일별 영업시간 · "Closed" | 중간 | `locations/models.py:28-47,70-82` · `templates/locations/location_page.html:49` | `Orderable`·`InlinePanel` 사용. 데이터 모양은 안 바뀜 |
| **영업 상태 문구(open/closed)** | **높음 (조용히 틀림)** | `locations/models.py:185-197` · `templates/locations/location_page.html:22-25` · `settings/base.py:148,154` | `datetime.now()`는 서버 로컬 시각(시간대 없음)인데 `TIME_ZONE='UTC'`·`USE_TZ=True`. 코드는 안 깨지지만 **컨테이너·OS의 TZ가 바뀌면 판정이 달라진다.** Python 3.12 이미지(`python:3.12-slim`)는 UTC 기본이라 개발 PC(Windows 로컬 시각)와 결과가 달라질 수 있다. 비교 시 서버 시각을 고정할 것 |
| 주소 · 지도 | 낮음 | `locations/models.py:201-206` · `settings/base.py:176` | 외부 Google Maps 키. 판과 무관 |

### 검색

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 검색: 글·빵·매장 매칭 | **높음 (결과가 달라짐)** | `search/views.py:94-104` · `settings/base.py:179-184`(`backends.database`) · `blog/models.py:91-93` · `breads/models.py:143-145` · `locations/models.py:160-163` | 현행 Wagtail의 DB 검색 백엔드는 SQLite에서 FTS를 쓰도록 바뀌어 왔다. 같은 낱말의 **결과 순서·건수가 달라질 수 있다.** 인덱스 재생성(`update_index`)이 필요하다 |
| 라벨 "Blog post:" · "Bread" · "Location:" | 낮음 | `templates/search/search_results.html:20-26` (`result.specific.content_type.model`) | 모델명 비교라 안정적 |
| 11개 이상 쪽 나눔 | 낮음 | `search/views.py:115-122` | Django `Paginator` |
| 검색어 기록 | 중간 | `search/views.py:6,106-109` (`wagtail.search.models.Query`) · `settings/base.py:44` (`search_promotions`) | `Query.get().add_hit()`·`search_promotions`가 8.1에도 있는지 확인 필요. 없으면 이 줄과 앱 등록 제거 필요 |
| 비공개 페이지 제외 | 낮음 | `search/views.py:94-104` (`.live()`) | |

### 문의

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 폼 필드 구성 | **높음** | `base/models.py:18,330-340,342-370` (`AbstractFormField`/`AbstractEmailForm`) · `base/migrations/0005_formfield_clean_name.py` | `wagtail.contrib.forms` 모델에 새 컬럼·필드 종류가 추가돼 왔다. 올린 뒤 새 마이그레이션이 만들어지고 기존 제출 내역에 영향을 줄 수 있다 |
| 감사 화면 | 중간 | `templates/base/form_page_landing.html:2,10` | `richtext` 필터는 `wagtailcore_tags`에 있음(이름 그대로 유지되는지 확인) |
| 제출 내용 저장 + 메일 | 중간 | `settings/dev.py:5`(콘솔 메일) · `settings/production.py:31` | 개발·운영 모두 콘솔 백엔드라 실제 메일은 안 나간다. 이 점은 현재도 같으므로 비교 기준에서 제외 |
| 폼 페이지 인트로 | 낮음(기존 문제) | `templates/base/form_page.html:11` (`page.intro`) | `FormPage` 모델(`base/models.py:342-370`)에 `intro` 필드가 보이지 않는다. 올리기 전에도 비어 나오는지 비교 필요 |

### 그 밖의 화면 · 템플릿

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| **템플릿 변수 `self`** (페이지 컨텍스트) | **높음** | `templates/base.html:7,12` · `includes/head.html:16-23` · `includes/header.html:27` · `base/gallery_page.html:5` · `blog/blog_page.html:6` · `locations/location_page.html:14` | 페이지 템플릿이 `self`에 의존한다(`page`로 쓰자는 권고가 오래됐음). 현행판에서 계속 제공되는지 확인 필요. 없으면 제목·`<head>`·히어로 이미지·브레드크럼이 한꺼번에 빈다 |
| **블록 템플릿의 `self`** | **높음** | `templates/blocks/*.html` (`blockquote.html:3-4` · `heading_block.html:6-13` · `image_block.html:4-5` · `paragraph_block.html:1` · `embed_block.html:3`) | StreamField 블록 렌더링에서 `self` 대신 `value`를 쓰라는 방향이다. 본문이 있는 모든 화면에 영향 |
| 이미지 자르기 (`fill-1920x600` 등) | 중간 | `templates/base/home_page.html:7,31,49` · `include/header-hero.html:4` · `tags/gallery.html:4` · 그 외 `{% image %}` 다수 | 필터 문법은 유지되나 **리디션 파일이 새로 만들어진다**(`app.json:12`가 `Rendition` 삭제를 하는 이유). 렌디션 파일명·포맷이 달라져 같은 크기인지 확인 필요 |
| 사이트맵 | 낮음 | `urls.py:8,22` | `wagtail.contrib.sitemaps`는 `INSTALLED_APPS`에 없지만 `django.contrib.sitemaps`는 있다(`settings/base.py:74`). 그대로 동작해야 함 |
| 문서 링크 `/documents/…` | 낮음 | `urls.py:7,18` | |
| 푸터 | 낮음 | `templatetags/navigation_tags.py:110-118` · `base/models.py:85-100` | RichTextField 출력 |
| 홈 히어로 · 추천 콘텐츠 | **높음** | `base/models.py:160-280` · `templates/base/home_page.html` | PageChooserPanel · StreamField · 이미지 다수(A4·A6) |

### 외부 연동 API

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| `/api/v2/pages/` 항목 이름·값 | **높음** | `bakerydemo/api.py:1-3,12-14` · `urls.py:23` · `settings/base.py:55`(`wagtail.api.v2`) | 기본 뷰셋을 그대로 쓰므로 응답 모양은 **Wagtail이 정한다.** 판이 바뀌면 필드 · `meta` 항목 · 번역 필터 등이 달라질 수 있다. 이 저장소에는 응답을 막아 줄 시리얼라이저가 없다 |
| `meta.total_count` · 정렬 · limit/offset | 중간 | 위와 같음 | 기본 `limit` · `WAGTAILAPI_LIMIT_MAX` 기본값이 바뀌지 않았는지 확인. 설정에 명시된 값이 없다 |
| `detail_url` · `html_url` | 중간 | 위와 같음 | `BASE_URL`(`settings/dev.py:8`)로 만들어진다. 번역 활성(`settings/base.py:189`) 시 URL이 달라질 수 있다 |
| `/api/v2/images/` · `documents/` | 중간 | `api.py:4-5,15-16` | import 경로(`wagtail.images.api.v2.views`)가 유지되는지 확인 |

### 데이터

| keep.md 기능 | 위험 | 근거 | 깨지는 이유 |
|---|---|---|---|
| 페이지 수 · 트리 · slug · 주소 | 중간 | `bakerydemodb`(SQLite) · `settings/base.py:116-121` | 마이그레이션이 Wagtail 쪽에서 `wagtailcore` 테이블을 여러 번 바꾼다(`base/migrations/0001_initial.py:20`은 `wagtailcore 0032`에 의존). **올리기 전에 DB 백업 필수** |
| **StreamField 본문이 올린 뒤에도 같은가** | **높음 (가장 위험)** | `base/models.py:124,174,306,350` · `blog/models.py:70` · `breads/models.py:101` · `locations/models.py:142` · `base/fixtures/bakerydemo.json`(`"body": "[{…"`처럼 JSON 문자열로 저장) | StreamField 저장 방식이 텍스트 → JSON 컬럼으로 바뀐 이력이 있다(`use_json_field`). 변환 마이그레이션이 필요하며, 블록 정의에 `use_json_field` 인자를 안 주는 현재 코드(위 줄들)는 새 판에서 그대로는 안 된다 |
| 이미지 레코드 · 파일 | 중간 | `base/management/commands/load_initial_data.py:19-32` · `media/` | 새 판의 이미지 모델에 필드가 추가될 수 있다(마이그레이션이 채움). 파일은 그대로 |
| 번역 페이지(en/de/ar) | **높음** | `settings/base.py:56,59,189-195` (`wagtail.locales` · `simple_translation` · `WAGTAIL_I18N_ENABLED`) · `base/fixtures/bakerydemo.json` | 번역 기능은 새 판에서 설정 이름·앱 구성이 바뀐 적이 있다. 번역본 주소가 같은지 직접 열어 비교 필요 |
| 초기 데이터 불러오기 | 중간 | `load_initial_data.py:34-44` (`loaddata` + `update_index`) | 픽스처가 옛 모델 모양이면 새 스키마에 안 들어갈 수 있다. 개발용이지만 새 환경 재현에 쓰인다 |

---

## C. 설정에 남은 것 (영향 작지만 정리 대상)

| 항목 | 근거 | 비고 |
|---|---|---|
| `USE_L10N = True` | `settings/base.py:152` | Django 5.0에서 제거됨. 남아 있어도 무시되지만 새 판에서는 경고 대상 |
| `DEFAULT_AUTO_FIELD = AutoField` | `settings/base.py:91` | 그대로 두어야 한다. 바꾸면 모든 앱이 마이그레이션을 새로 만들려 든다 |
| `django-dotenv` | `manage.py:5,9` · `requirements/base.txt:2` | `dotenv.read_dotenv()`는 이 패키지 전용 API. 유지보수 상태 확인 필요(교체하면 `manage.py`와 `vagrant/provision.sh:33`도 바꿔야 함) |
| `from __future__ import unicode_literals` | `blog/models.py:1` | 무해, 정리 대상 |
| 공개 키가 코드에 박혀 있음 | `settings/base.py:176` | 업그레이드와 무관한 보안 메모 |

---

## D. 확인 순서 (제안, 아직 아무것도 안 함)

1. **올리기 전 기준 저장**: `notes/keep.md`의 「확인 방법」대로 화면과 `/api/v2/pages/`·`images/`·`documents/` JSON을 저장. `bakerydemodb`와 `media/` 백업.
2. **Python 3.12 새 가상환경**에서 먼저 의존성만 풀어 본다(A1·A2·A11). 여기서 풀리지 않으면 이후 단계가 의미 없다.
3. A3·A4(import 경로) → A5·A6(마이그레이션) → A7(modeladmin) 순으로 `manage.py check`와 `makemigrations --check`가 깨끗해질 때까지.
4. StreamField 변환 마이그레이션(B-데이터)을 **DB 복사본**에서 먼저 돌리고 본문 화면을 비교.
5. 검색(B-검색)은 `update_index` 뒤에 keep.md 예시 낱말로 건수 · 순서를 비교.
6. 운영 설정(A8 · A9 · A12)은 마지막에, 개발 설정이 통과한 뒤.

### 이 조사에서 확인하지 못한 것
- Wagtail 7·8에서 새로 바뀐 점(위 표의 「확인 필요」 항목 전부).
- 실제 import·`manage.py check` 실행 결과(`.venv`에 패키지 없음).
