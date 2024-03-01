# 작업
## 2024.02.16
* 홈화면 스타일 구현
## 2024.02.17
* 기본세팅
* react navigation 설정
* 하단 네이게이션 구현
* 상태바 높이 조절
```js
      <View
        style={{
          paddingTop: Platform.OS === "ios" ? 0 : StatusBar.currentHeight,
        }}
      >
        <StatusBar />
      </View>
```
## 2024.02.18
* navigation/stack추가 -> +클릭시 택시운행기록장 나오게 하기

## 2024.02.20
* RecordScreen 화면 구현
* RecordScreen 헤더 뒤로가기

## 2024.02.22
* RecordScreen useReducer, useEffect로 입력 구현
* [useReducer 참고자료](https://chanhuiseok.github.io/posts/react-11/)
* React Native에서는 HTML의 input 요소와 달리 onChange 이벤트에 e.target이 존재하지 않습니다.
대신 onChangeText 이벤트를 사용하여 TextInput의 값이 변경될 때마다 새로운 값을 전달합니다.
따라서 위의 코드를 수정하여 TextInput 요소의 onChangeText 이벤트를 사용해야 합니다. 아래는 수정된 코드입니다.
```js
onChangeText={(text) => onChange("card", isNum(text))}
```

## 2024.02.23
* react-native-calendars설치
* Calendar 커스텀
* [react-native-calendars 커스텀 참고 자료](https://code-masterjung.tistory.com/127)

## 2024.02.24
- RecordScreen의 입력부분, 입력표시부분 컴포넌트로 분리
- 캘린더 모달화면 구현

## 2024.02.26
- +버튼 클릭시 현재 날짜 등록
- 달력 모달 클릭시 입력화면에 날짜 등록
- [react navigation에서 파라미터 넘겨는 방법](https://lucky516.tistory.com/283)
```js
// 파라미터 넘겨주기
import { useNavigation } from "@react-navigation/native";

const RecordScreen = ({ route }) => { // import안써도 됨
  const navigation = useNavigation();
  const { selectedDate } = route.params;

  // 이전 페이지로 이동
  const goBack = () => {
    navigation.goBack();
  };
...
}
```

## 2024.02.27
- 달력모달에서 날짜 클릭후 확인하면 해당 날짜 나오기 구현

## 2024.02.28
- HomeScreen 공통 컴포넌트로 교체 및 월별 달력 구현

## 2024.02.29
- CalendarScreen 화면 구현 및 달력 연결