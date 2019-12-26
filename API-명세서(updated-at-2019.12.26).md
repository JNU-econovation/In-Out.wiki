### 로그인 화면
> [GET] /login


### 로그인
> [POST] /login

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|password|String|


### 로그아웃
> [GET] /logout


### 마이페이지
> [GET] /mypage


### 마이페이지 수정
> [PUT] /mypage/update

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|name|String|
|password|String|


### 관리자 페이지
> [GET] /admin


### 회원 정보
> [GET] /admin/members


### 회원 삭제
> [DELETE] /admin/members/{memberID}/delete


### 회원 정보 수정
> [PUT] /admin/members/{memberID}/update

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|password|String|
|type|String|


### 출입 신청 정보
> [GET] /admin/registers


### 출입 신청 화면
> [GET] /register


### 출입 신청
> [POST] /regeister/process

**Parameter**

|Key|Type|
|--------|----|
|memberId|int|
|reason|String|
