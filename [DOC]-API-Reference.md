# API Reference

## /auth

### GET /auth/github
> github에 로그인 요청

- **Required** : NONE
- **Response** : NONE

### GET /auth/github/callback
> github 로그인 성공 시 자동으로 호출

- **Required** : NONE
- **Response**
    [PARAM] token="JWT_TOKEN"
    -> CLIENT_URL/social?token="JWT_TOKEN"으로 redirect

<br>

## /user

### GET /user
> 모든 사용자 조회

- **Required** : NONE
- **Response**

```json=
{
    "data": [
        {
            "_id": 1,
            "nickname": "JuHy",
            "email": "leon6095@gmail.com",
            "github_id": "JuHyeon-Lee",
            "profile_img_url": "https://......"
            
        },
        {
            "_id": 2,
            "nickname": "JuHy",
            "email": "leon6095@gmail.com",
            "github_id": "JuHyeon-Lee",
            "profile_img_url": "https://......"
            
        },
        ...
    ]
}
```

<br>

## /issue

### GET /issue?{status}
> 조건에 맞는 이슈 목록 조회

- **Required**
> 모든 파라미터는 nullable / label은 여러 개 가능

| Key         | Container | DataType | Detail            |
| ---------   | --------- | -------- | ----------------- |
| `is_open`   | QUERY     | Integer  | Open(1)/Closed(0) |
| `author`    | QUERY     | Integer  | Author ID         |
| `label`     | QUERY     | Integer  | Label ID          |
| `milestone` | QUERY     | Integer  | Milestone ID      |
| `assignee`  | QUERY     | Integer  | Assignee ID       |

- **Response**

```json=
{
    "data": [
        {
            "id": 1,
            "is_open": true,
            "title": "test issue 1",
            "createdAt": "2020-11-05T08:48:29.000Z",
            "updatedAt": "2020-11-05T08:48:29.000Z",
            "milestone_id": 1,
            "author_id": 1,
            "user": {
                "github_id": "JuHyeon-Lee"
            },
            "milestone": {
                "title": "WEEK 1"
            },
            "labels": [
                {
                    "id": 1,
                    "name": "API",
                    "color": "#000000"
                },
                {
                    "id": 2,
                    "name": "Feature",
                    "color": "#FFFFFF"
                }
            ]
        },
        {
            "id": 2,
            "is_open": true,
            "title": "test issue 2",
            "createdAt": "2020-11-05T08:48:29.000Z",
            "updatedAt": "2020-11-05T08:48:29.000Z",
            "milestone_id": 2,
            "author_id": 2,
            "user": {
                "github_id": "meinewq"
            },
            "milestone": {
                "title": "WEEK 2"
            },
            "labels": [
                {
                    "id": 1,
                    "name": "API",
                    "color": "#000000"
                }
            ]
        }
    ]
}
```

### GET /issue/{issue_id}
> 이슈 상세 내용 조회

- **Required**

| Key        | Container | DataType | Detail   |
| ---------- | --------- | -------- | -------- |
| `issue_id` | PARAM     | Integer  | Issue ID |

- **Response**
> M to N 관계는 별도로 요청 / 1:N 관계는 포함

```json=
{
    "data": {
        "_id": 1,
        "is_open": 1,
        "title": "이슈 제목",
        "author_id": 1,
        "author_github_id": "JuHyeon-Lee"
        "milestone_id": 1,
        "milestone_title": "WEEK1",
        "created_at": "2017-02-27T10:03:30.212Z",
        "updated_at": "2017-02-27T10:03:30.212Z"
    }
    
}
```

### POST /issue
> 이슈 생성

### PUT /issue/title
> 이슈 제목 수정

- **Required**

| Key     | DataType | Detail   |
| ------- | -------- | -------- |
| `id`    | String   |          |
| `title` | Integer  | Issue ID |

- **Response** : NONE

### PUT /issue/state
> 이슈 상태 수정

- **Required**

| Key       | DataType | Detail            |
| --------- | -------- | ----------------- |
| `is_open` | Integer  | Open(1)/Closed(0) |

- **Response** 
    - **Success Response:**
        - **Code:** 200
        - **Content:** `{ id : 12 }`
    - **Error Response:**
        - **Code:** 401 UNAUTHORIZED
        - **Content:** `{ error : "Log in" }`

### PUT /issue/assignee

### PUT /issue/milestone

### PUT /issue/label

### GET /issue/{issue_id}/label

### GET /issue/{issue_id}/comment

### GET /issue/{issue_id}/milestone

<br>

## /comment

### GET /comment
> 이슈 내의 모든 코멘트 조회

- **Required**

| Key  | Container | DataType | Detail   |
| ---- | --------- | -------- | -------- |
| `id` | PARAM     | Integer  | Issue ID |

- **Response**

```json=
{
    "data": [
        {
            "_id": 1,
            "mandatory": 1,
            "issue_id": 123,
            "user_id": 1,
            "detail": "코멘트 내용",
            "created_at": "",
            "updated_at": ""
            
        },
        {
            "_id": 2,
            "mandatory": 0,
            "issue_id": 123,
            "user_id": 2,
            "detail": "코멘트 내용2",
            "created_at": "",
            "updated_at": ""
            
        },
        ...
    ]
}
```

### GET /comment/cnt

<br>

## /label

### GET /label/{Issue_ID}

<br>

## /milestone

### GET /milestone
> 현재 생성된 모든 MileStone을 조회
- **Required**: NONE
- **Response**
```json=
{
    "data": [
        {
            "_id": 1,
            "is_open": 1,
            "title": "마일스톤 제목",
            "description": "마일스톤 설명",
            "due_date": "2017-02-27T10:03:30.212Z",
            "deleted_at": "2017-02-27T10:03:30.212Z",
            "total_issue_cnt": 5,
            "open_issue_cnt": 2,
            "close_issue_cnt": 3,
            "progress_rate": 60
        },
        
        },
        ...
    ]
}
```

마일스톤 이름, 완료일, 설명, 진행률, 해당 마일스톤과 관련된 오픈/클로즈 이슈의 개수
2. Milestone 추가
Milestone을 추가합니다.

제목, 완료 날짜(옵션), 설명(옵션)을 입력받습니다.
3. Milestone 수정
Milestone의 속성값을 수정합니다.

제목, 완료 날짜(옵션), 설명(옵션)을 입력받습니다.
