# Orbit — GitHub Pages 배포

## 게시 방법
1. GitHub에 로그인하고 새 저장소(repository)를 만듭니다. 예: `orbit-game`
2. 이 폴더 안의 `index.html`을 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 `Deploy from a branch`를 선택합니다.
5. Branch는 `main`, 폴더는 `/(root)`로 선택하고 **Save**를 누릅니다.
6. 잠시 기다린 뒤 표시되는 `https://계정이름.github.io/orbit-game/` 주소로 게임을 엽니다.

## YouTube 오류 153
- `index.html`을 더블클릭해 `file://`로 열지 말고, 반드시 GitHub Pages의 HTTPS 주소로 접속하세요.
- 이 버전은 `strict-origin-when-cross-origin` referrer 정책과 HTTPS 페이지 origin 전달을 설정합니다.
- 광고 차단기, 개인정보 보호 확장 기능, 브라우저의 추적 방지 기능이 YouTube iframe을 차단할 수 있습니다. 문제가 계속되면 해당 사이트에서 일시적으로 비활성화해 테스트하세요.
- 일부 영상은 업로더가 외부 사이트 임베드를 금지했거나 지역/연령/계정 제한이 있어 재생되지 않을 수 있습니다. 그런 영상은 코드로 우회할 수 없습니다.

## 참고
YouTube/Spotify는 각 플랫폼의 공식 임베드 플레이어를 사용합니다. 플랫폼 정책과 영상/트랙의 임베드 허용 여부에 따라 재생 가능 여부가 달라질 수 있습니다.
