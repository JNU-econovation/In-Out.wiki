### 로그인
> [POST] /api/login

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|password|String|

**Return**

token(header, info, key)
클라이언트에서 리다이렉트

이후 사용자에 대한 정보를 토큰에서 가져올 것임
header에 박는데 Auth-token으로 박을 거임.
1차적으로 검증하고 verified 결과값에 따라 처리함.


### 로그아웃
> [POST] /api/logout


### 마이페이지 수정
> [PUT] /api/mypage/update

**Parameter**

|Key|Type|
|------------------|------|
|memberId|int|
|name|String|
|old_password|String|
|new_password|String|
|new_password_again|String|


### 회원 정보 등록
> [POST] /api/admin/members/create

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|name|String|
|password|String|
|role|String|


### 회원 정보 수정
> [PUT] /api/admin/members/{memberID}/update

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|name|String|
|role|String|


### 출입 신청 정보
> [GET] /api/admin/enrollments?date=

**Parameter**

|Key|Type|
|----|---|
|date|int|


### 출입 신청
> [POST] /api/enrollment/process

> [PUT] /api/enrollment/process

**Parameter**

|Key|Type|
|--------|------|
|memberId|int|
|reason|String|


### 출입 신청(이미 한 경우)

> [GET] /api/enrollment/processed

**Return**

**Parameter**

|Key|Type|
|--------|------|
|name|String|
|reason|String|
|role|String|

