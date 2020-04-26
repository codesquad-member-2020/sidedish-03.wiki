# API Error Response에 대한 설명

모든 Error Response는 같은 형식을 가집니다.  
예를 들어, `/api/best/1`을 요청할 경우 다음과 같은 값을 리턴하게 됩니다.

```json
{
  "status": 404,
  "message": "해당 베스트 반찬 목록은 존재하지 않아요!",
  "code": "C001",
  "errors": []
}
```

물론 응답 상태도 status에 해당하는 정보를 드립니다.

message에는 오류에 대한 직접적인 정보를 넣어드립니다. 대부분의 경우 메시지만 읽고 처리가 가능합니다.

code에는 해당 오류 코드가 들어갑니다. 같은 오류여도 어떤 상황에 발생했는지 달라질 경우를 대비해 만들어두었습니다.

errors에는 오류에 대한 상세 정보가 필요한 경우 추가합니다. 대개의 경우 해당 항목은 빈 List(empty List)로 반환됩니다.

## 관리하고 있는 Business Exception의 종류

Business Exception의 경우 비즈니스 로직(일반적인 코드 로직)에서 발생하는 Exception을 다룹니다.  
Java의 Enum 타입으로 관리하고 있으며, 각각의 Enum 객체는 응답 상태코드, 에러 코드, 오류 메시지를 담고 있습니다.

아래의 코드 중 400, 405, 500 응답을 제외한 모든 응답은 Business Exception입니다.

```java
// Common
ENTITY_NOT_FOUND(404, "COM001", " Entity Not Found"),
INVALID_TYPE_VALUE(400, "COM002", "Wrong Type"),
INVALID_INPUT_VALUE(400, "COM003", "Wrong InputValue"),
METHOD_NOT_ALLOWED(405, "COM004", "Change Http Method"),
INTERNAL_SERVER_ERROR(500, "COM005", "백엔드 개발자라 죄송합니다..."),
// User
USER_NOT_FOUND(404, "U001", " 해당 사용자가 존재하지 않습니다."),
LOGIN_REQUIRED(401, "U002", " 로그인을 해주세요."),
// Dish
DISH_NOT_FOUND(404, "D001", " 해당 반찬은 존재하지 않아요!"),
// FoodType
FOOD_TYPE_NOT_FOUND(404, "FT001", "해당 음식종류는 존재하지 않아요!"),
// Category
CATEGORY_NOT_FOUND(404, "C001", "해당 베스트 반찬 목록은 존재하지 않아요!")
```