![KakaoTalk_20210828_235853926](https://user-images.githubusercontent.com/68575268/131222256-fa9c9f32-eba8-4853-9b4b-4d7ab450e48a.jpg)

```javascript
// toolkit

import { createSlice } from '@reduxjs/toolkit';

const name = 'user';

const initialState = {
  loading: false,
  isLoggedIn: false,
  error: null,
};

const slice = createSlice({
  name,
  initialState,
  reducers: {
    signInSuccess: (state, action) => {
      return {
        loading: false,
        isLoggedIn: true,
        error: null,
      };
    },
    signInFailure: (state, action) => {
      return {
        loading: false,
        isLoggedIn: false,
        error: action.payload,
      };
    },
    signOut: (state, action) => {
      return {
        loading: false,
        isLoggedIn: false,
        error: null,
      };
    },
  },
});

// createSlice의 reducer에 배정해서 action creator까지 만들었음
// 'name/00' 으로 type이 지정됨

export const { signInRequest, signInSuccess, signInFailure, signOut } =
  slice.actions;
export default slice.reducer;

```


```javascript
// saga

import { all, call, put, takeLatest } from 'redux-saga/effects';
import { signInFailure, signInSuccess, signOut } from 'store/modules/user';
import authAPI from 'api/auth';

// worker함수
function* userSignIn(action) {
  try {
    yield call(authAPI.signIn, action.payload);
    yield put(signInSuccess);
    //yield put({ type: 'user/signInSuccess' });
  } catch (error) {
    yield put(signInFailure);
  }
}

function* userSignOut(action) {
  try {
    yield call(authAPI.signOut);
    yield put(signOut);
    //yield put({ type: 'user/signOut' });
  } catch (error) {
    console.error(error);
  }
}

// watcher 함수
function* watchUser() {
  yield all([
    yield takeLatest('SIGN_IN', userSignIn), // action.type을 적거나 action creator를 적거나
    yield takeLatest('SIGN_OUT', userSignOut),
  ]);
}

export default watchUser;

```

```javascript
// store/index
import { combineReducers } from 'redux';
import { configureStore } from '@reduxjs/toolkit';
import logger from 'redux-logger';
import createSagaMiddleware from 'redux-saga';
import thunk from 'redux-thunk';
import { persistReducer } from 'redux-persist';
import persistStore from 'redux-persist/es/persistStore';
import storage from 'redux-persist/lib/storage';
import { all } from 'redux-saga/effects';
import user from 'store/modules/user';
import userSaga from 'store/saga/user';

const rootReducer = combineReducers({
  user,
});

function* rootSaga() {
  yield all([userSaga()]);
}

// redux-persist
const persistConfig = {
  key: 'root',
  storage,
  whitelist: ['user'],
};
const _persistReducer = persistReducer(persistConfig, rootReducer);

// make saga
const sagaMiddleware = createSagaMiddleware();

// make store
export const store = configureStore({
  reducer: _persistReducer,
  middleware: [thunk, sagaMiddleware, logger],
});

sagaMiddleware.run(rootSaga);

export const persistor = persistStore(store);

```

```javascript
// login modal
const loginInfoSubmit = async data => {
    dispatch({ type: 'SIGN_IN', payload: data }); // watch 함수에 적힌 action.type을 
    history.push('/');
    closeLoginModal();
  };
```