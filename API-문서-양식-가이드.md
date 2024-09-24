# {API_NAME} API Docs
- 저자 : 안석환
- 문서 종류 : 가이드

## 배경 및 목적
api 문서 작업을 사람이 직접 수정하고 작성하게 되면 잘못된 정보가 기입이 되는 것과 실시간으로 업데이트가 되지 못한다는 휴먼에러가 발생할 수 있습니다.<br>
이를 방지하고자 클라이언트 측과의 요청 및 응답 정보를 직접 작성하는 것이 아닌 자동화하기 위해 **_RestDocs_** 를 도입하고자 합니다.<br>

### Rest Docs를 도입한 이유
spring에서는 주로 api 문서 생성을 자동화하는 도구로 Rest Docs와 Swagger를 이용함
  - swagger는 어노테이션 기반으로 손 쉽게 api를 문서화 할 수 있다는 장점이 있지만 문서와 관련된 정보들이 비즈니스 로직에 포함된다는 불편함이 존재
  - 반면 Rest Docs의 경우 테스트 기반으로 api가 문서화 되기 때문에 swagger보다 신속하지 않지만, 테스트 기반으로 api가 생성되기에 신뢰성이 높음


## Rest Docs의 동작 방식
![rest docs 동작방식](https://github.com/choorai/excuse-me-backend/assets/70303795/43046d63-dfec-49bc-a051-9dbd780b5c53)

Rest Docs의 동작 방식은 크게 2가지 방식으로 동작을 합니다.
1. 테스트 코드를 통해서 snippet을 생성
2. 생성된 snippet을 Asciidoctor가 문서로 제작

## 문서 작성 법
예시) 회고 룸 생성하기
```java
// security 인증 정보를 처리하기 위해 추가한 어노테이션
@DisplayName("회고룸 생성 api 문서 테스트")
@Test
void create_api() throws Exception {
    // given
    final CreateRequest request = new CreateRequest("1주차 개발 회고", "1주차 동안 부족했던 점, 개선할 점 회고", "KPT", "01:00:00");
    final CreateResponse response = new CreateResponse("17dbc794-c5a8-4b55-bc16-a3a678cae452");

    given(retrospectRoomService.create(any(CreateRequest.class)))
        .willReturn(response);
    // when
    final ResultActions result = this.mockMvc.perform(
        post("/retrospect-room/")
            .content(objectMapper.writeValueAsString(request))
            .contentType(MediaType.APPLICATION_JSON)
            .accept(MediaType.APPLICATION_JSON)
    );

    // then
    result.andExpect(status().isCreated())
        .andDo(document("retrospect-room-create",
            getDocumentRequest(),
            getDocumentResponse(),
            requestFields(
                fieldWithPath("subject").type(JsonFieldType.STRING).description("회고 주제"),
                fieldWithPath("details").type(JsonFieldType.STRING).description("회고 상세 내용"),
                fieldWithPath("retrospectType").type(JsonFieldType.STRING).description("회고 종류"),
                fieldWithPath("timeLimit").type(JsonFieldType.STRING).description("회고 제한 시간")
            ),
            responseFields(
                fieldWithPath("share_link").type(JsonFieldType.STRING).description("회고 공유 링크")
            )
            ));
}
```
테스트가 통과하면 `build -> generated-snippets -> {설정한 identifier}` 에 snippet들이 생성됨

![image](https://github.com/user-attachments/assets/70addaae-ecd8-4a94-9317-d3a60459a835)

생선된 snippet들을 모아서 문서화 해주는 명령어를 작성

`src -> docs -> asciidoc`에 `.adoc`파일을 생성
ex) retrospect-room.adoc

```adoc
= Retrospect-room Api 문서
:doctype: book
:icons: font
:source-highlighter: highlightjs
:toc: left
:toclevels: 3

== 회고룸 생성하기

=== Request

include::{snippets}/retrospect-room-create/request-fields.adoc[]
include::{snippets}/retrospect-room-create/http-request.adoc[]

=== Response

include::{snippets}/retrospect-room-create/response-fields.adoc[]
include::{snippets}/retrospect-room-create/http-response.adoc[]

```
이후 터미널에 `./gradlew asciidoctor`를 실행하면 `build -> docs -> asciidoc`에 문서가 생성됨

![image](https://github.com/user-attachments/assets/8f646e0b-3e95-49d5-93b5-1857fd584f74)


### 최종 결과물

![image](https://github.com/user-attachments/assets/542d5d0e-f1f1-4b8b-9ba0-36d0c176bd4d)


