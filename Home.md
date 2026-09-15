# JBroEngine 위키

JBroEngine 이 **어떻게 생겼고 왜 그렇게 생겼는지** 설명한다.

여기 적는 것은 잘 바뀌지 않는 것들이다. 모듈 경계, 오브젝트 모델, 참조 규칙, DLL ABI, 스크립트 API, 리플렉션 형식.
**오늘 어디까지 됐고 다음에 뭘 하는지는 여기 없다.** 그건 [tasks/todo.md](https://github.com/taku7664/JBroEngine/blob/main/tasks/todo.md) 가 갖고 있고, 하루 단위로 움직인다.

규칙의 원문은 [docs/ProjectRule.md](https://github.com/taku7664/JBroEngine/blob/main/docs/ProjectRule.md) 다. 이 위키와 어긋나면 원문이 맞다.
본문의 `D-42` 같은 표시는 todo.md Decisions 의 번호다.

## 목차

| | 쪽 | 무엇 |
|---|---|---|
| 1 | [엔진 개요](01-Overview) | 무엇을 만드는 물건인지, 자주 나오는 말 |
| 2 | [모듈 구조](02-Module-Structure) | 모듈 열일곱, 의존 방향, 스크립트가 보는 층과 못 보는 층 |
| 3 | [오브젝트 모델](03-Object-Model) | Canvas · GameObject · 컴포넌트 · 레이어 · 시스템, 그리고 프레임 한 번 |
| 4 | [참조와 식별자](04-References-And-Ids) | 무엇을 가리킬 때 무엇을 쓰나 |
| 5 | [스크립트 경계](05-Script-Boundary) | 게임 DLL 이 호스트와 만나는 자리. ABI 와 핫 리로드 |
| 6 | [스크립트 API](06-Script-API) | C++ 스크립트가 쓸 수 있는 것 전부 |
| 7 | [리플렉션과 직렬화](07-Reflection) | `JBRO_FIELD`, 타입 설명서, `.jcanvas` |
| 8 | [렌더링과 플랫폼](08-Rendering-And-Platform) | 패킷 수집, RHI 경계, 입력 |
| 9 | [에디터](09-Editor) | 패널·커맨드·위젯. 되돌리기를 지키는 규칙 |
| 10 | [설계 결정의 근거](10-Design-Decisions) | 왜 그렇게 정했나. 버린 안까지 |
| 11 | [코딩 규칙](11-Coding-Rules) | 이름·메모리·검증·커밋 |

## 처음이라면

[개요](01-Overview)와 [오브젝트 모델](03-Object-Model)만 읽으면 나머지가 그 위에 얹힌다.
스크립트만 쓸 사람은 [스크립트 API](06-Script-API) 하나면 되고, 엔진 안을 고칠 사람은 [모듈 구조](02-Module-Structure)를 먼저 본다.

## 쓰지 않은 것

**JBroScript(`.jscript`)와 컴파일러 `jbroc` 은 여기 없다.** 아직 한 줄도 구현하지 않았고 설계가 크게 바뀔 수 있다.
위키에 문법표를 실어 두면 있는 물건처럼 읽힌다. 지금까지 정리한 것은
[tasks/jbroscript-syntax.md](https://github.com/taku7664/JBroEngine/blob/main/tasks/jbroscript-syntax.md) 와
[tasks/jbroc-rules.md](https://github.com/taku7664/JBroEngine/blob/main/tasks/jbroc-rules.md) 에 있다.

에셋 로드, 3D 렌더, 물리 충돌 해결처럼 **자리만 잡아 둔 것**은 해당 쪽에서 그렇다고 밝혀 적었다.
