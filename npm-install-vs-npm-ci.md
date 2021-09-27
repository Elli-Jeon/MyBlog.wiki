npm install을 하면 package.lock.json이 자꾸 변경되는 일이 발생한다.
이걸 github에 그냥 올려버리면 만 줄 씩 변하고 그럼

https://webisfree.com/2020-05-25/npm-package-lock-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%82%AC%EC%9A%A9-%EB%B0%A9%EB%B2%95
https://medium.com/@trustyoo86/package-lock-json%EC%97%90-%EB%8C%80%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-57ba51bdc365

이 두 설명에 따르면 package.lock.json을 무시하거나 하라는데


https://docs.npmjs.com/cli/v7/commands/npm-ci

npm ci를 사용하면 package-lock.json에 따라서 설치를 한다고 한다. package.json의 내용이 다르면 error가 나온다고 하니 그 때 package.json을 수정하면 되겠지. 
(yarn.lock에 대한 내용은 못 찾아봤다.)
