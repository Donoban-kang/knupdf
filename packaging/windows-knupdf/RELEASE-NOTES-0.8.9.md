KnuPdf 0.8.9 시험판입니다. 0.8.8에서 바뀐 점만 적었습니다. 기능 전체는 [0.8.0 안내](https://github.com/Donoban-kang/knupdf/blob/main/packaging/windows-knupdf/RELEASE-NOTES-0.8.0.md)를 보세요.

## 바뀐 점

- **글상자 주석의 한글이 `?`로 바뀌지 않습니다**: 글상자, 설명선, 입력(Fill & Sign) 텍스트, 측정 표시에 쓴 한글이 PDF에 저장되면서 `?????`로 바뀌던 문제를 고쳤습니다.
  - 원인: 주석의 겉모양을 서유럽 문자 전용 글꼴(Helvetica)로만 그려서, 한글이 모두 `?`로 저장됐습니다. 입력한 원문은 주석 안에 남아 있었습니다.
  - 이제: 한글, ※ ○ □ ■ ① ㈜ ㎡ 같은 기호, 전각 문자는 PDF 표준의 한국어 글꼴(`HYGoThic-Medium`)로 그리고, 영문과 숫자는 지금처럼 Helvetica로 그립니다. 인쇄에도 그대로 적용됩니다.
  - 이미 `?`로 저장된 주석: 해당 주석을 한 번 편집해 다시 게시하면 한글로 다시 그려집니다.
  - 알아둘 점:
    - 한자는 계속 `?`로 나오고 "그릴 수 없음" 표시가 붙습니다.
    - 글꼴을 PDF에 넣지 않는 방식이라, 한글 글꼴이 전혀 없는 PC의 뷰어에서는 한글 부분이 비어 보일 수 있습니다.
    - KnuPdf 화면에서는 한글 글자 사이가 조금 넓어 보일 수 있습니다.

## 내려받기 (Windows 10/11, 64비트)

| 파일 | 용도 |
|---|---|
| `KnuPdf-0.8.9-windows-x64-setup.exe` | 설치 프로그램. 이전 버전이 설치된 PC에서는 덮어서 설치하면 됩니다. |
| `KnuPdf-0.8.9-windows-x64-portable.zip` | 설치 없이 쓰는 휴대용판. 압축을 풀고 `KnuPdf.exe`를 실행합니다. |

설치 파일은 코드 서명이 없어 Windows Defender가 잘못 탐지할 수 있습니다. 그럴 때는 휴대용 zip을 쓰세요.

## 파일 확인값 (SHA-256)

```
232cbfbf4fc92e8e9af063cc6f36757e8af72bf68f845db40399d8dbf3566505  KnuPdf-0.8.9-windows-x64-setup.exe
928d217ad21b3715d6deda275ff4f51792be4e271a9f5e6441eadc7719a8a124  KnuPdf-0.8.9-windows-x64-portable.zip
```
