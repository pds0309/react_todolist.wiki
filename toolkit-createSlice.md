### Ducks pattern

 * 액션 타입(Actions),
 * 액션 생성 함수(Action Creators),
 * 리듀서(Reducer)가
 * 모두 들어있어 하나의 파일에 작성하는 것


<br>


### toolkit createSlice

 * result:
```
{
    name : string,
    reducer : ReducerFunction,
    actions : Record<string, ActionCreator>,
    caseReducers: Record<string, CaseReducer>.
    getInitialState: () => State
}
```

 * desc:
    슬라이스는 액션 생성자와 리듀서를 정의하고 내보내기 위한 "Redux Ducks" 패턴과 개념상 매우 유사합니다.
    개념적으로 "Redux duck" 코드 구조와 유사합니다. 사용하는 실제 코드 구조는 사용자에게 달려 있습니다.
 * ref:
     https://redux-toolkit.js.org/api/createSlice#return-value

 * ducks pattern reference:
    https://github.com/erikras/ducks-modular-redux

 * 기존에는 액션생성함수와 액션 타입을 선언해 사용했다면
 * createSlice는 액션을 선언하고
 * 해당 액션이 dispatch 되면 바로 state을 가지고 해당 액션을 처리한다.