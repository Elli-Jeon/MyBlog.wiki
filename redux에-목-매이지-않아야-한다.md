1. FE에서 리덕스를 통해 BE에서 받은 데이터를 주무르기 시작하며 FE와 BE의 경계가 모호해짐. FE는 UI설계에 집중

https://kjwsx23.tistory.com/552

https://maxkim-j.github.io/posts/react-query-preview

https://velog.io/@yrnana/redux-saga%EB%A5%BC-%EC%B6%94%EC%B2%9C%ED%95%98%EC%A7%80-%EC%95%8A%EB%8A%94-%EC%9D%B4%EC%9C%A0

최근의 흐름에 따르면 react-query를 통해 BE의 데이터를 받아오고 client 단에서 할 상태 관리는 리덕스보다 훨씬 가벼운 context나 recoil 등을 통해서 할 수 있다는 생각이 들었다. redux는 너무 무거우니깐.

만약 REST API가 아니라 GraphQL을 사용한다면 Apollo client를 고려해보자. 