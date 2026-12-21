# VOTE

투표(Poll) 안드로이드 앱입니다. 로그인한 뒤 투표 목록을 보고, 항목을 골라 투표하고, 결과를 확인합니다.

## 기술
- Kotlin, Jetpack Compose (Material 3)
- ViewModel + Repository 구조, Retrofit으로 서버 API 호출
- minSdk 24, targetSdk 36

## 구조
| 위치 | 내용 |
|---|---|
| `app/src/main/java/ui/` | 화면(`LoginScreen`, `poll/` 목록·상세·투표·결과)과 ViewModel |
| `app/src/main/java/com/example/myapplication/data/` | API 인터페이스, Retrofit 설정, Repository, 응답 모델 |

## 실행
1. Android Studio에서 이 폴더를 엽니다.
2. SDK 경로는 `local.properties`의 `sdk.dir`에 Android Studio가 자동으로 적어 줍니다 (깃에는 올리지 않음).
3. 서버 주소는 `data/RetrofitClient.kt`에서 확인·수정합니다.
4. `Run 'app'`을 누릅니다.
