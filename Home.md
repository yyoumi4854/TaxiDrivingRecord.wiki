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