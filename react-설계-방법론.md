다음의 4 파트로 구분해서 리액트 설계 진행
1. 화면에 보여지는 UI 파트 : react
2. UI 작동을 구현 : react로 적어 custom hook으로 따로 정리
3. 전역 state : redux
4. 전역 state의 작동 (비즈니스 로직) : redux-saga

다음의 과정을 거쳐서 작성
1. useState와 useEffect를 사용, UI를 page에 구현
2. 따로 빼낼 수 있는 컴포넌트를 분리 (ex. header, footer, navigation)
3. useState와 useEffect를 사용해서 구현한 UI 작동 로직을 custom hook으로 분리 (가능하면 재사용 가능하도록?)
4. 다른 페이지, 다른 컴포넌트에서도 사용해야하는 state를 redux로 관리


3번 예시

```javascript
// profile.jsx


 /* 게임, 클랜, 개인 세부정보 창 열고 닫기 */
  const [gameExpanded, setGameExpanded] = useState(false);
  const [clanExpanded, setClanExpanded] = useState(false);
  const [personalDetailExpanded, setPersonalDetailExpanded] = useState(false);

  const handleGameExpandClick = () => {
    setGameExpanded(!gameExpanded);
  };

  const handleClanExpandClick = () => {
    setClanExpanded(!clanExpanded);
  };

  const handlePersonalDetailExpandClick = () => {
    setPersonalDetailExpanded(!personalDetailExpanded);
  };
  /* -------------------------------------------------------- */
```
요런 부분을 커스텀 훅으로 바깥으로 분리해서 return 만 주어 사용 가능하도록 하여, UI / UI 작동 로직을 분리

https://engineering.linecorp.com/ko/blog/line-securities-frontend-3/ 

- 참조


그러면 커스텀 훅에도 폴더를 두어서 페이지 별로 넣어두어야 할듯.


https://kyounghwan01.github.io/blog/React/custome-hook/#%E1%84%8F%E1%85%A5%E1%84%89%E1%85%B3%E1%84%90%E1%85%A5%E1%86%B7-%E1%84%92%E1%85%AE%E1%86%A8


요런식으로 재사용이 가능하면 제일 좋을듯. 생각나는 거로는 모달 창을 열고 닫는 거 하나랑, submit 버튼 누르면 axios로 날라가는 거 두 개

