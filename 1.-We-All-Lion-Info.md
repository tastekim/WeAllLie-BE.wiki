# 🙌 Welcome to the WeAreLie wiki!
'We All Lie'는 보드게임 ‘스파이 폴’을 모티브로 해서 온라인 화상채팅을 이용해서 비대면 보드게임 서비스를 제공하는 프로젝트입니다 !


여기는 프로젝트를 진행하면서 나온 내용들을 정리한 wiki 입니다 !
처음 노션 페이지에 적어놓았던 내용들을 wiki에 문서화해서 보기 쉽게 정리해놓았습니다.

### 목차
1. [멤버 소개](#1._멤버_소개_및_역할)
2. [프로젝트 구성](#2._프로젝트_구성)
3. [ERD](3._ERD)
4. [API 명세서](4._API_명세서)
5. [Socket 명세서](5._Socket_명세서)
6. [Trouble Shooting](6._Trouble_Shooting)
---
## 1. 멤버 소개 및 역할
|포지션|이름|역할|git|
|:---|----|:----|:---|
|BE.L|김연석|Game 관련 socket 로직, 프로젝트 셋팅|https://github.com/tastekim|
|BE|최윤진|Game 관련 socket 로직,|https://github.com/yunjin5450|
|BE|김형석|Room, Chat 관련 socket 로직|https://github.com/kimhsno1|
|BE|송민형|User, Chat 관련 socket 로직, 인증 관련 API|https://github.com/Minhyeong-S|

## 2. 프로젝트 구성
```
.
├── nodemon.json
├── package-lock.json
├── package.json
├── server.js
└── src
    ├── app.js
    ├── game
    │   ├── game-provider.js
    │   ├── game-repo.js
    │   └── game-socket.js
    ├── middlewares
    │   ├── auth-middleware.js
    │   ├── login-middleware.js
    │   └── passport
    │       ├── index.js
    │       └── kakao-stratege.js
    ├── redis.js
    ├── rooms
    │   ├── room-repo.js
    │   └── room-socket.js
    ├── schemas
    │   ├── game.js
    │   ├── index.js
    │   ├── room.js
    │   └── user.js
    ├── socket.js
    └── users
        ├── user-provider.js
        ├── user-repo.js
        └── user-route.js


```

## 3. ERD
![drawSQL-export-2022-11-16_11_32](https://user-images.githubusercontent.com/112174727/202126930-2c945e03-f9c0-4a05-90a9-eb1a013c8ab8.png)

