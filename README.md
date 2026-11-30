# hello-foss

FOSS KNOU 회원이 **첫 Pull Request**를 연습하는 저장소입니다.
`members` 폴더에 내 소개 파일 하나를 추가하는 PR을 보내면, 임원이 리뷰하고 합쳐 드려요.
실제 오픈소스 프로젝트와 똑같은 과정(포크 → 브랜치 → 커밋 → PR → 리뷰 → 머지)을 부담 없이 해 볼 수 있어요.

자세한 설명과 그림은 홈페이지의 [첫 오픈소스 기여 가이드](https://fossknou.org/contribute)를 참고하세요.

## 이렇게 해 보세요

1. 오른쪽 위 **Fork** 버튼을 눌러 내 계정에 복사본을 만듭니다.
2. 내 복사본을 내려받고 브랜치를 만듭니다.
   ```bash
   git clone https://github.com/내아이디/hello-foss.git
   cd hello-foss
   git switch -c add-내아이디
   ```
3. [`members/_template.md`](members/_template.md)를 복사해 `members/내아이디.md` 파일을 만들고 내용을 채웁니다.
   ```bash
   cp members/_template.md members/내아이디.md
   ```
4. 커밋하고 내 복사본에 올립니다.
   ```bash
   git add members/내아이디.md
   git commit -m "내아이디 소개 추가"
   git push origin add-내아이디
   ```
5. GitHub에 뜨는 **Compare & pull request** 버튼을 눌러 PR을 보냅니다. 본문에 `Closes #1`은 적지 마세요. 1번 이슈는 모두가 함께 쓰는 이슈라 열어 둡니다.
6. 리뷰에서 고칠 점을 받으면 같은 브랜치에서 고쳐 다시 `git push` 하세요. 합쳐지면 첫 기여 완료!

## 규칙

- 파일 이름은 **내 GitHub 아이디**로 합니다. (`members/moonjikwang.md`)
- 내 파일만 추가·수정합니다. 다른 사람 파일은 건드리지 않아요.
- 개인정보(전화번호, 학번, 주소)는 적지 마세요.

소개 파일 말고도 README 다듬기, 오타 고치기 같은 기여도 환영해요. [이슈 목록](../../issues)에서 `good first issue` 라벨을 찾아보세요.

## 라이선스

이 저장소의 문서는 [CC BY-SA 4.0](LICENSE)으로 공개합니다. PR을 보내면 내 기여도 같은 라이선스로 공개하는 데 동의한 것으로 봅니다.
