
# Rolling API Documentation

## 개요

Rolling API는 웹 상에서 롤링 페이퍼 서비스를 제공하는 플랫폼을 위한 API입니다.  
이 문서는 수신자, 메시지, 리액션 등의 관리에 필요한 엔드포인트와 데이터 모델을 설명합니다.

### 기본 정보

- **API 제목**: Rolling API
- **버전**: v1
- **호스트**: rolling-api.vercel.app
- **프로토콜**: HTTPS
- **기본 경로**: `/`
- **consumes 콘텐츠 타입**: `application/json`
- **produces 콘텐츠 타입**: `application/json`

### 보안

- **보안 정의**: 기본 인증 (Basic Authentication)

## 엔드포인트

### 1. 배경 이미지 (Background Images)

#### 1.1 배경 이미지 목록 조회

- **URL**: `/background-images/`
- **메서드**: `GET`
- **설명**: 사용 가능한 배경 이미지의 목록을 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json  
      {
        "imageUrls": [
          "https://picsum.photos/id/683/3840/2160",
          "https://picsum.photos/id/24/3840/2160",
          "https://picsum.photos/id/599/3840/2160",
          "https://picsum.photos/id/1058/3840/2160"
        ]
      }
    ```

### 2. 프로필 이미지 (Profile Images)

#### 2.1 프로필 이미지 목록 조회

- **URL**: `/profile-images/`
- **메서드**: `GET`
- **설명**: 사용 가능한 프로필 이미지의 목록을 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json  
      {
        "imageUrls": [
          "https://learn-codeit-kr-static.s3.ap-northeast-2.amazonaws.com/sprint-proj-image/default_avatar.png",
          "https://picsum.photos/id/522/100/100",
          "https://picsum.photos/id/547/100/100",
          "https://picsum.photos/id/268/100/100",
          "https://picsum.photos/id/1082/100/100",
          "https://picsum.photos/id/571/100/100",
          "https://picsum.photos/id/494/100/100",
          "https://picsum.photos/id/859/100/100",
          "https://picsum.photos/id/437/100/100",
          "https://picsum.photos/id/1064/100/100"
        ]
      }
    ```

### 3. 메시지 (Messages)

#### 3.1 메시지 조회

- **URL**: `/{team}/messages/{id}/`
- **메서드**: `GET`
- **설명**: 특정 팀의 메시지를 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 메시지의 고유 식별자.

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "id": 32,
      "team": "0-3",
      "recipientId": 2,
      "sender": "김영희",
      "profileImageURL": "https://example.com/profile.jpg",
      "relationship": "가족",
      "content": "열심히 일하세요!",
      "font": "Pretendard",
      "createdAt": "2023-11-01T08:33:02.124377Z"
    }
    ```

#### 3.2 메시지 수정 (전체 업데이트)

- **URL**: `/{team}/messages/{id}/`
- **메서드**: `PUT`
- **설명**: 특정 팀의 메시지를 전체적으로 수정합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 메시지의 고유 식별자.

- **본문**:
  ```json
  {
    "team": "0-3",
    "recipientId": 2,
    "sender": "김영희",
    "profileImageURL": "https://example.com/profile.jpg",
    "relationship": "가족",
    "content": "변경된 메시지 내용",
    "font": "Pretendard"
  }
  ```

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "id": 32,
      "team": "0-3",
      "recipientId": 2,
      "sender": "김영희",
      "profileImageURL": "https://example.com/profile.jpg",
      "relationship": "가족",
      "content": "변경된 메시지 내용",
      "font": "Pretendard",
      "createdAt": "2023-11-01T08:33:02.124377Z"
    }
    ```

#### 3.3 메시지 수정 (부분 업데이트)

- **URL**: `/{team}/messages/{id}/`
- **메서드**: `PATCH`
- **설명**: 특정 팀의 메시지를 부분적으로 수정합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 메시지의 고유 식별자.

- **본문**:
  ```json
  {
    "content": "부분적으로 변경된 메시지 내용"
  }
  ```

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "id": 32,
      "team": "0-3",
      "recipientId": 2,
      "sender": "김영희",
      "profileImageURL": "https://example.com/profile.jpg",
      "relationship": "가족",
      "content": "부분적으로 변경된 메시지 내용",
      "font": "Pretendard",
      "createdAt": "2023-11-01T08:33:02.124377Z"
    }
    ```

#### 3.4 메시지 삭제

- **URL**: `/{team}/messages/{id}/`
- **메서드**: `DELETE`
- **설명**: 특정 팀의 메시지를 삭제합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 메시지의 고유 식별자.

##### 응답 구조

- **204 No Content**: 메시지가 성공적으로 삭제되었습니다.


### 4. 수신자 (Recipients)

#### 4.1 수신자 목록 조회

- **URL**: `/{team}/recipients/`
- **메서드**: `GET`
- **설명**: 특정 팀의 수신자 목록을 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).

- **쿼리 파라미터**:
  - `limit`: 페이지당 반환할 수신자 수 (선택적).
  - `offset`: 결과의 시작 인덱스 (선택적).

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "count": 5,
      "next": "https://rolling-api.vercel.app/0-3/recipients/?limit=3&offset=4",
      "previous": "https://rolling-api.vercel.app/0-3/recipients/?limit=3&offset=1",
      "results": [
        {
          "id": 2,
          "name": "홍길동",
          "backgroundColor": "green",
          "backgroundImageURL": null,
          "createdAt": "2023-10-26T13:19:31.401765Z",
          "messageCount": 3,
          "reactionCount": 48,
          "topReactions": ["😊", "👍", "❤️"]
        }
      ]
    }
    ```

#### 4.2 수신자 생성

- **URL**: `/{team}/recipients/`
- **메서드**: `POST`
- **설명**: 특정 팀에 새로운 수신자를 생성합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).

- **본문**:
  ```json
  {
    "name": "홍길동",
    "backgroundColor": "purple",
    "backgroundImageURL": "https://example.com/background.jpg"
  }
  ```

##### 응답 구조

- **201 Created**:
  - **본문**: 
    ```json
    {
      "id": 13,
      "name": "홍길동",
      "backgroundColor": "purple",
      "backgroundImageURL": "https://example.com/background.jpg",
      "createdAt": "2023-11-01T08:00:09.135025Z",
      "messageCount": 0,
      "reactionCount": 0,
      "topReactions": []
    }
    ```

#### 4.3 수신자 조회

- **URL**: `/{team}/recipients/{id}/`
- **메서드**: `GET`
- **설명**: 특정 팀의 특정 수신자를 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 수신자의 고유 식별자.

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "id": 2,
      "name": "홍길동",
      "backgroundColor": "green",
      "backgroundImageURL": null,
      "createdAt": "2023-10-26T13:19:31.401765Z",
      "messageCount": 3,
      "reactionCount": 48,
      "topReactions": ["😊", "👍", "❤️"]
    }
    ```

#### 4.4 수신자 삭제

- **URL**: `/{team}/recipients/{id}/`
- **메서드**: `DELETE`
- **설명**: 특정 팀의 특정 수신자를 삭제합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `id`: 수신자의 고유 식별자.

##### 응답 구조

- **204 No Content**: 수신자가 성공적으로 삭제되었습니다.

### 5. 메시지 관리 (Recipient Messages)

#### 5.1 수신자에 대한 메시지 목록 조회

- **URL**: `/{team}/recipients/{recipient_id}/messages/`
- **메서드**: `GET`
- **설명**: 특정 팀의 특정 수신자에게 달린 메시지 목록을 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `recipient_id`: 수신자의 고유 식별자.

- **쿼리 파라미터**:
  - `limit`: 페이지당 반환할 메시지 수 (선택적).
  - `offset`: 결과의 시작 인덱스 (선택적).

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "count": 3,
      "next": null,
      "previous": "https://rolling-api.vercel.app/0-3/recipients/2/messages/?limit=3",
      "results": [
        {
          "id": 32,
          "recipientId": 2,
          "sender": "김영희",
          "profileImageURL": "https://example.com/profile.jpg",
          "relationship": "가족",
          "content": "열심히 일하세요!",
          "font": "Pretendard",
          "createdAt": "2023-11-01T08:33:02.124377Z"
        }
      ]
    }
    ```

#### 5.2 수신자에 대한 메시지 생성

- **URL**: `/{team}/recipients/{recipient_id}/messages/`
- **메서드**: `POST`
- **설명**: 특정 팀의 특정 수신자에게 새로운 메시지를 생성합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `recipient_id`: 수신자의 고유 식별자.

- **본문**:
  ```json
  {
    "sender": "김영희",
    "relationship": "가족",
    "content": "열심히 일하세요!",
    "font": "Pretendard",
    "profileImageURL": "https://example.com/profile.jpg"
  }
  ```

##### 응답 구조

- **201 Created**:
  - **본문**: 
    ```json
    {
      "id": 33,
      "recipientId": 2,
      "sender": "김영희",
      "profileImageURL": "https://example.com/profile.jpg",
      "relationship": "가족",
      "content": "열심히 일하세요!",
      "font": "Pretendard",
      "createdAt": "2023-11-01T08:35:12.124377Z"
    }
    ```

### 6. 리액션 (Reactions)

#### 6.1 수신자에 대한 리액션 목록 조회

- **URL**: `/{team}/recipients/{recipient_id}/reactions/`
- **메서드**: `GET`
- **설명**: 특정 팀의 특정 수신자에게 달린 리액션 목록을 조회합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `recipient_id`: 수신자의 고유 식별자.

- **쿼리 파라미터**:
  - `limit`: 페이지당 반환할 리액션 수 (선택적).
  - `offset`: 결과의 시작 인덱스 (선택적).

##### 응답 구조

- **200 OK**:
  - **본문**: 
    ```json
    {
      "count": 5,
      "next": null,
      "previous": "https://rolling-api.vercel.app/0-3/recipients/2/reactions/?limit=2&offset=1",
      "results": [
        {
          "id": 24,
          "recipient_id": 2,
          "emoji": "😍",
          "count": 15
        }
      ]
    }
    ```

#### 6.2 수신자에 대한 리액션 생성

- **URL**: `/{team}/recipients/{recipient_id}/reactions/`
- **메서드**: `POST`
- **설명**: 특정 팀의 특정 수신자에게 새로운 리액션을 추가합니다.

##### 요청 구조

- **헤더**:
  - `Authorization`: Basic <encoded_credentials>

- **경로 파라미터**:
  - `team`: 팀의 식별자 (예: `0-3`).
  - `recipient_id`: 수신자의 고유 식별자.

- **본문**:
  ```json
  {
    "emoji": "🥰",
    "type": "increase"
  }
  ```

##### 응답 구조

- **201 Created**:
  - **본문**: 
    ```json
    {
      "id": 25,
      "recipient_id": 2,
      "emoji": "🥰",
      "count": 1
    }
    ```

## 데이터 모델 정의 (Definitions)

### 1. 메시지 생성 (MessageCreate)

- **설명**: 새로운 메시지를 생성하기 위한 데이터 모델입니다.

#### 필수 속성

- `team`: 팀 식별자 (문자열).
- `recipientId`: 수신자의 고유 식별자 (정수).
- `sender`: 메시지를 남긴 사람의 이름 (문자열).
- `profileImageURL`: 발신자의 프로필 이미지 URL (문자열, URI 형식).
- `relationship`: 발신자와 수신자의 관계 (`친구`, `지인`, `동료`, `가족` 중 하나).
- `content`: 메시지 내용 (문자열).
- `font`: 메시지에 사용된 폰트 (`Noto Sans`, `Pretendard`, `나눔명조`, `나눔손글씨 손편지체` 중 하나).

#### 예시

```json
{
  "team": "0-3",
  "recipientId": 2,
  "sender": "김영희",
  "profileImageURL": "https://example.com/profile.jpg",
  "relationship": "가족",
  "content": "열심히 일하세요!",
  "font": "Pretendard"
}
```

### 2. 수신자 (Recipient)

- **설명**: 수신자를 나타내는 데이터 모델입니다.

#### 필수 속성

- `team`: 팀 식별자 (문자열).
- `name`: 수신자의 이름 (문자열).
- `backgroundColor`: 수신자의 페이지에 사용할 배경색 (`beige`, `purple`, `blue`, `green` 중 하나).

#### 선택 속성

- `backgroundImageURL`: 배경 이미지 URL (문자열, URI 형식).
- `createdAt`: 수신자가 생성된 시점 (문자열, DateTime 형식, 읽기 전용).
- `messageCount`: 수신자에게 달린 총 메시지 수 (정수, 읽기 전용).
- `reactionCount`: 수신자에게 달린 총 리액션 수 (정수, 읽기 전용).
-

 `topReactions`: 수신자에게 달린 상위 리액션 목록 (문자열 배열, 읽기 전용).

#### 예시

```json
{
  "team": "0-3",
  "name": "홍길동",
  "backgroundColor": "purple",
  "backgroundImageURL": "https://example.com/background.jpg"
}
```

### 3. 리액션 생성 (ReactionCreate)

- **설명**: 새로운 리액션을 생성하기 위한 데이터 모델입니다.

#### 필수 속성

- `emoji`: 리액션을 나타내는 이모지 (문자열).
- `type`: 리액션의 증가/감소를 나타내는 유형 (`increase`, `decrease` 중 하나).

#### 예시

```json
{
  "emoji": "🥰",
  "type": "increase"
}
```

### 4. 리액션 조회 (ReactionRetrieve)

- **설명**: 특정 수신자에게 달린 리액션을 나타내는 데이터 모델입니다.

#### 필수 속성

- `id`: 리액션의 고유 식별자 (정수, 읽기 전용).
- `emoji`: 리액션을 나타내는 이모지 (문자열).
- `count`: 리액션이 사용된 횟수 (정수).

#### 예시

```json
{
  "id": 24,
  "recipient_id": 2,
  "emoji": "😍",
  "count": 15
}
```