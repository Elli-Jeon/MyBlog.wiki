```javascript
// App.js

import { StylesProvider, ThemeProvider } from '@material-ui/styles';

function App() {
  return (
    <>
      <StylesProvider injectFirst>  // 요걸로 material ui를 styled components 처럼 쓸 수 있게 해줌
        <ThemeProvider theme={theme}>
        <GlobalStyle />
        <Router>
          <Header />
          <Switch>
            <Route exact path="/clans" component={Clans} />
            <Route path="*" component={NotFound} />
          </Switch>
        </Router>
        </ThemeProvider>
      </StylesProvider>
    </>
  );
}
```


```javascript
// material theme
import { createTheme } from '@material-ui/core/styles';

const theme = createTheme({
  palette: {
    primary: {
      main: 'rgb(0,0,0,0)',
    },
  },
});

export default theme;
```
참고 : https://iamssen.medium.com/material-ui-%EC%99%80-styled-components-%EB%A5%BC-%EC%84%9E%EC%96%B4%EC%84%9C-%EC%93%B8%EB%95%8C-%EC%84%B8%ED%8C%85%ED%95%B4%EC%A4%98%EC%95%BC-%ED%95%98%EB%8A%94-%EA%B2%83-76570015a89


```javascript
import styled from 'styled-components';  // 일반적인 div 같은 거는 styled-components 사용하고
import { Button } from '@material-ui/core'; // material ui에서 제공해주는 것들을 받아서 
import { styled as materialStyled } from '@material-ui/core/styles'; // styled-components 스타일로 스타일링
import MainContainer from 'styles/MainContainer';

export const haha = materialStyled(Button)`
  
`;

```

참고 : https://velog.io/@mandariin/React%EC%97%90%EC%84%9C-Material-UI-styled-components-%EC%A1%B0%ED%95%A9-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0