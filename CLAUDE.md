# bakerydemo 현행화

이 저장소를 **Wagtail 8.1 · Django 6 · Python 3.12**로 올린다. 올린 뒤에도 지킬 기능은 `notes/request.md` 대로다. 문제 목록은 `notes/problems.md`에 있다.

## 폴더

| 폴더 | Claude 권한 |
|---|---|
| `notes/` | 묻지 않고 쓴다 |
| `tests/expected/` | 고치지 않는다 |
| `requirements/` · `.claude/` | 쓸 때마다 묻고 고친다 |

- 위에 없는 폴더(앱 코드 등)는 규칙을 두지 않는다. 고칠 때마다 묻는다.

## 실행

가상환경을 켜지 않고 그 Python을 직접 부른다. 명령은 저장소 맨 위 폴더에서 실행한다(PowerShell 표기).

- 앱 Python: `.\.venv\Scripts\python.exe`
- 서버: `.\.venv\Scripts\python.exe manage.py runserver 8040`
- 테스트: `.\.venv\Scripts\python.exe manage.py test`
- 명령은 한 줄에 하나씩 실행한다. `;` · `&&`로 잇거나 `cd`를 붙이지 않는다.

## 공통 규칙

- 목표 판(Wagtail 8.1 · Django 6 · Python 3.12)으로 **한 번에** 올린다. 중간 판에 멈춰 가며 올리지 않는다.
- 테스트가 실패하면 테스트와 기대값(`tests/expected/`)은 그대로 두고 **멈춘다.** 실패 출력을 보고하고 사람에게 묻는다.
- `git commit` · `git tag`는 사람이 한다. 요청받지 않으면 하지 않는다.
- 답과 보고는 한국어로 쓴다.

## 보고 틀

1. 결론 한 줄
2. 표 하나: 구분 | 항목 | 결과 | 근거(파일:줄 또는 명령 출력)
3. 내가 판단할 것: 사람이 정하거나 직접 확인할 것 1~3줄

- 직접 확인하지 못한 것은 「추측」이라고 쓴다.
- 테스트 결과는 명령 출력에서만 옮긴다.
