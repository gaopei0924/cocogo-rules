# Cocogo

대역 리더. 원문 한 줄, 번역 한 줄. 원서 한 권을 끝까지 읽어낼 수 있습니다.

웹 페이지, 선택한 텍스트, 동영상 자막을 지원합니다. OpenAI · Claude · Gemini · DeepL 등의 키를 직접 설정할 수 있습니다.

**개인정보처리방침:** [gaopei0924.github.io/cocogo-rules/privacy.html](https://gaopei0924.github.io/cocogo-rules/privacy.html)

---

## 이 저장소는 무엇인가요

Cocogo의 **공개 자산**을 보관합니다. 확장 프로그램이 실행 중에 가져다 씁니다.

| 파일 | 용도 |
| --- | --- |
| `cocogo-rules_v2.json` | 사이트 적응 규칙 (안정판) |
| `cocogo-rules-on_v2.json` | 사이트 적응 규칙 (번역 기본 켜짐) |
| `cocogo-rules-off_v2.json` | 사이트 적응 규칙 (번역 기본 꺼짐) |
| `version.txt` | 업데이트 확인용 버전 정보 |
| `README*.md` | 확장 프로그램 '정보' 페이지에 표시되는 내용 |

---

## 사이트 적응 규칙

사이트마다 구조가 크게 다릅니다. 적응 규칙은 **본문이 어느 요소에 있는지**, 그리고 **건드리면 안 되는 영역**(내비게이션, 버튼, 코드 블록)이 어디인지를 Cocogo에 알려줍니다.

규칙은 구독 방식으로 배포되므로 확장 프로그램을 다시 설치하지 않아도 갱신됩니다.

### 문제 신고

번역이 엉뚱한 곳에 붙거나, 문단이 누락되거나, 메뉴까지 번역되나요? URL과 스크린샷을 첨부해 [이슈를 등록](https://github.com/gaopei0924/cocogo-rules/issues/new)해 주세요.

### 안전에 관하여

이곳의 규칙 파일에는 **선택자와 스타일만 있고 코드는 전혀 없습니다**. Cocogo는 원격 구독 규칙을 불러올 때도 실행 가능한 스크립트 항목(`injectJs`, `transStartHook`, `transEndHook`)을 제거한 뒤 사용하며, 2.1.0 버전부터는 사용자가 직접 입력한 규칙을 포함해 규칙 안의 코드를 전혀 실행하지 않습니다.

따라서 이 규칙 배포처가 침해되더라도 사용자가 방문하는 페이지에서 코드가 실행될 수 없습니다.

---

## 라이선스

### Cocogo 확장 프로그램 본체

Cocogo는 **GNU General Public License v3.0(GPL-3.0-only)** 에 따라 배포됩니다.

Cocogo는 **[KISS Translator](https://github.com/fishjar/kiss-translator)**(저작자: **Gabe**, 동일하게 GPL-3.0)의 2차적 저작물입니다. 원저작권 표시는 GPL-3.0 제4조에 따라 이 프로젝트의 `LICENSE` 및 `NOTICE` 파일에 온전히 보존되어 있습니다.

GPL-3.0 제6조에 따라, Cocogo를 받은 사람은 이에 대응하는 완전한 소스 코드를 받을 권리가 있습니다.

> **소스 코드**: [github.com/gaopei0924/cocogo](https://github.com/gaopei0924/cocogo). Chrome 웹 스토어의 각 버전에는 대응하는 태그가 있습니다(예: 2.1.0은 `cocogo-v2.1.0`).

### 사이트 적응 규칙

이 저장소의 `cocogo-rules*.json`은 **MIT License**로 공개된 **[kiss-rules](https://github.com/fishjar/kiss-rules)**(저작자: Gabe)를 기반으로 합니다. 감사를 표합니다.

### 무보증 고지

이 프로그램은 "있는 그대로" 제공되며, 상품성이나 특정 목적에의 적합성을 포함한 어떠한 종류의 보증도 하지 않습니다. 품질과 성능에 관한 위험은 전적으로 사용자가 부담합니다. 자세한 내용은 GPL-3.0 제15조 및 제16조를 참조하세요.
