## 1. 명명 규칙
- 카멜 케이스을 사용한다.
- 상수는 영문 대문자 스네이크 표기법(Snake case)를 사용.
- 생성자는 대문자 카멜 케이스을 사용한다.
- 변수, 함수에는 카멜 케이스을 사용한다.
- (지역 변수 or private 변수)명은 '_'로 시작한다.
- URL, HTML 같은 범용적인 대문자 약어는 대문자 그대로 사용한다.

<br>

## 2. ESlint 및 Prettier 설정 통일하기

- .eslintrc

```
module.exports = {
    "parserOptions": {
        "ecmaVersion": 9
    },
    "extends": ["airbnb-base", "prettier"],
    "env": {
        "browser": true,
        "node": true,
    },
    "plugins": ['import', "prettier"],
    "rules": {
        "prettier/prettier": "error"
    }
};
```

- .prettier

```
{  
  "singleQuote": true, // " " 대신 ' ' 를 사용
  "semi": true, // 문장 끝에는 ; 를 붙여줌
  "useTabs": false, // 탭을 누르면 tab이 안되고 스페이스 여러 칸이 들어감
  "tabWidth": 2, // 탭 간격을 스페이스 2칸으로 함
  "trailingComma": "all", // 객체의 마지막 요소 뒤에 , 를 붙여줌
  "printWidth": 100 // 한 줄의 길이가 100을 넘지 않도록 함
  "arrowParens": "always" // 화살표 함수 사용 시 파라미터를 항상 괄호로 감싼다
}
```

- settings.json

```
{
    ...
    "editor.formatOnSave": true,
    "eslint.autoFixOnSave": true
}
```