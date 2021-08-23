![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00550b33-c21e-43fd-9555-afb58fbd969d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/00550b33-c21e-43fd-9555-afb58fbd969d/Untitled.png)

# API Endpoints

오늘의 트래픽 요약 **/api/traffics/summaries/{type}**

- /api/traffics/summaries/all
- /api/traffics/summaries/threat
- /api/traffics/summaries/level

실시간 트래픽 **/api/traffics/{period}**

- /api/traffics/five_minute
- /api/traffics/day
- /api/traffics/week

로그 검색 **/api/logs**

- /api/logs/all
- /api/logs/unknown

공격 유형 **/api/threats**

- /api/threats

---

## 오늘의 트래픽 요약 (`/traffics/summaries`)

> 모든 트래픽의 수, 공격 트래픽의 수, 오늘의 보안 레벨을 반환한다.

- / : 오늘의 트래픽 요약
- all : 오늘부터 -24시간의 **모든 트래픽량**
- threat : 오늘부터 -24시간의 **모든 공격 트래픽량**
- level : -24 시간 동안 발생한 트래픽 대비 오늘의 보안 수준

- request examples (더보기 클릭)

    ```jsx
    HTTP/1.1 GET http://server.com/api/traffics/summaries
    HTTP/1.1 GET http://server.com/api/traffics/summaries/all
    HTTP/1.1 GET http://server.com/api/traffics/summaries/threat
    HTTP/1.1 GET http://server.com/api/traffics/summaries/level
    ```

- response examples (더보기 클릭)

    ```jsx

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    {
    		"totalTraffic":
    		{
    				"id":1,
    				"count":78921,
    				"timestamp":"2021-08-12T15:59:36.946549"
    		},
    		"abnormalTraffic":
    		{
    				"id":1,
    				"count":821,
    				"timestamp":"2021-08-12T15:59:36.946575"
    		},
    		"securityLevel":
    		{
    				"level":3,
    				"description":"주의 단계 (이상 트래픽 0.01%)- 이상 트래픽이 다수 탐지되고 있습니다.",
    				"ratio":"0.0412%"
    		}
    }

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    {
    		"id":1,
    		"count":2912,
    		"timestamp":"2021-08-08T19:56:03.715734"
    }

    //////////////////

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    {
    		"id":1,
    		"count":2912,
    		"timestamp":"2021-08-08T19:56:03.715734"
    }

    ///////////////// 
    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    {
    		"level":3,
    		"description":"주의 단계 (이상 트래픽 0.01%)- 이상 트래픽이 다수 탐지되고 있습니다.",
    		"ratio":"0.0412%"
    }
    ```

---

## 실시간 트래픽 (`/api/traffics/`)

> 현재 시간으로부터 특정 **Period** 만큼 8개의 트래픽 개수 배열을 반환한다.

현재 시간으로부터 period 만큼 시간 * 8 개의 Array 반환

- /week : 오늘 ~ 7일 전 * 8 개
- /day : 오늘 ~ 1시간 전 * 8 개
- /five_minute : 오늘 ~ 5분 전 * 8 개

- request examples (더보기 클릭)

    ```jsx
    HTTP/1.1 GET http://server.com/api/traffics/week
    HTTP/1.1 GET http://server.com/api/traffics/day
    HTTP/1.1 GET http://server.com/api/traffics/five_minute
    ```

- response examples (더보기 클릭)

    ```jsx
    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    [
    		{ "id":1,"count":0,"timestamp":"2021-08-09T20:46:40.108232" },
    		{ "id":2,"count":0,"timestamp":"2021-08-02T20:46:40.108232" },
    		{ "id":3,"count":0,"timestamp":"2021-07-26T20:46:40.108232" },
    		{ "id":4,"count":0,"timestamp":"2021-07-19T20:46:40.108232" },
    		{ "id":5,"count":0,"timestamp":"2021-07-12T20:46:40.108232" },
    		{ "id":6,"count":0,"timestamp":"2021-07-05T20:46:40.108232" },
    		{ "id":7,"count":0,"timestamp":"2021-06-28T20:46:40.108232" },
    		{ "id":8,"count":0,"timestamp":"2021-06-21T20:46:40.108232" }
    ]

    ////////////////////

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    [
    		{"id":1,"count":0,"timestamp":"2021-08-09T20:49:32.223023"},
    		{"id":2,"count":0,"timestamp":"2021-08-08T20:49:32.223023"},
    		{"id":3,"count":0,"timestamp":"2021-08-07T20:49:32.223023"},
    		{"id":4,"count":0,"timestamp":"2021-08-06T20:49:32.223023"},
    		{"id":5,"count":0,"timestamp":"2021-08-05T20:49:32.223023"},
    		{"id":6,"count":0,"timestamp":"2021-08-04T20:49:32.223023"},
    		{"id":7,"count":0,"timestamp":"2021-08-03T20:49:32.223023"},
    		{"id":8,"count":0,"timestamp":"2021-08-02T20:49:32.223023"}
    ]

    ///////////////////

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    [
    		{"id":1,"count":0,"timestamp":"2021-08-09T20:50:24.321118"},
    		{"id":2,"count":0,"timestamp":"2021-08-09T20:45:24.321118"},
    		{"id":3,"count":0,"timestamp":"2021-08-09T20:40:24.321118"},
    		{"id":4,"count":0,"timestamp":"2021-08-09T20:35:24.321118"},
    		{"id":5,"count":0,"timestamp":"2021-08-09T20:30:24.321118"},
    		{"id":6,"count":0,"timestamp":"2021-08-09T20:25:24.321118"},
    		{"id":7,"count":0,"timestamp":"2021-08-09T20:20:24.321118"},
    		{"id":8,"count":0,"timestamp":"2021-08-09T20:15:24.321118"}
    ]
    ```

---

## 로그 검색 (`/api/logs`)

> 24시간 동안 발생한 모든 로그를 반환하고, 지금까지 존재하는 모든 미확인 로그를 반환한다.

- /all : 모든 정상/비정상 로그 확인
- /unknown : 모든 식별 불가 로그 확인

- request examples (더보기 클릭)

    ### Request

    ```jsx
    HTTP/1.1 GET http://server.com/api/logs/all
    HTTP/1.1 GET http://server.com/api/logs/unknown
    ```

- response examples (더보기 클릭)

    ### Response

    ```jsx
    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    [
    		{
    				"ip":"192.168.0.1",
    				"userId":null,
    				"timestamp":"2021-08-13T18:03:12.674118",
    				"method":"GET",
    				"uri":null,
    				"protocol":null,
    				"resCode":null,
    				"resDataSize":null,
    				"referer":null,
    				"userAgent":null
    		},

    		...

    		{
    				"ip":"192.168.0.1","userId":null,
    				"timestamp":"2021-08-13T18:03:12.674169",
    				"method":"DELETE",
    				"uri":null,
    				"protocol":null,
    				"resCode":null,
    				"resDataSize":null,
    				"referer":null,
    				"userAgent":null
    		}
    ]

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    [
    		{
    				"id":1,
    				"ip":"192.168.0.1",
    				"data":"/url"
    		},
    		{
    				"id":2,
    				"ip":"192.168.0.1",
    				"data":"/url"
    		},
    		{
    				"id":3,
    				"ip":"192.168.0.1",
    				"data":"/url"
    		},
    		{
    				"id":4,
    				"ip":"192.168.0.1",
    				"data":"/url"
    		}
    ]
    ```

---

## 공격 유형 (`/api/threats`)

> 최근 14일 동안 발생한 모든 공격 로그 중 각각 유형에 따른 공격 로그의 개수를 반환한다.

- 공격 유형  확인하기
- 확인 가능한 공격 유형
    1. SQL-Injection
    2. RFI
    3. Web Shell
    4. XSS

- request examples (더보기 클릭)

    ### Request

    ```jsx
    HTTP/1.1 GET http://server.com/api/threats/
    ```

- response examples (더보기 클릭)

    ### Response

    ```jsx
    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    {
    		"sqli":{
    				"id":1,
    				"count":821,
    				"timestamp":"2021-07-30T18:09:47.574852"
    		},
    		"rfi":{
    				"id":1,
    				"count":821,
    				"timestamp":"2021-07-30T18:09:47.574852"
    		},
    		"wshell":{
    				"id":1,
    				"count":821,
    				"timestamp":"2021-07-30T18:09:47.574852"
    		},
    		"xss":{
    				"id":1,
    				"count":821,
    				"timestamp":"2021-07-30T18:09:47.574852"
    		}
    }
    ```