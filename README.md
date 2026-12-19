# Setmon Android

> **One moment, every hour** — 좋아요도 댓글도 없는, 나만의 순간 영상 일기

매시 정각 알림이 오면 2초짜리 순간을 찍고, 하루 브이로그와 한 달 사진 캘린더로 모아 보는 **Setmon** 의 Android 앱입니다.

- 서버: [BE_dev](https://github.com/Team-setmon-dev/BE_dev)

## 설치 (APK)

- 위치: 레포 최상위 [`setmon.apk`](setmon.apk) (`main` 브랜치)
- 바로 다운로드: [setmon.apk 다운로드](https://github.com/Team-setmon-dev/FE_dev/raw/main/setmon.apk)
- Android 8.0(API 26) 이상에서 설치할 수 있으며, 설치할 때 "출처를 알 수 없는 앱" 허용이 필요할 수 있습니다.

## 주요 기능

- 촬영: 알림을 누르면 바로 카메라가 열리고, 최대 2초 녹화 → 반복 재생으로 확인 → 달력에 보일 대표 프레임 선택 → S3 업로드. 같은 시간대에 다시 찍으면 교체
- 캘린더: 날짜마다 대표 썸네일이 보이는 월별 사진 캘린더, 달력 꾸미기, 한 달 달력을 이미지로 저장
- 하루 상세: 브이로그 재생·상태 배지, 시간대별 클립 타임라인, 대표 클립 지정, 클립 삭제, 브이로그를 갤러리(`Movies/Setmon`)에 저장·공유
- 친구: 친구 코드로 요청·수락·삭제, 책갈피 탭으로 친구 캘린더 열람 (읽기 전용)
- 알림: FCM 촬영 알림·브이로그 완성 알림 표시, 탭하면 해당 화면으로 이동
- 마이페이지: 친구 코드, 알림 시간대·on/off 설정, 로그아웃·회원 탈퇴

## Tech Stack

- Kotlin 2.2, Jetpack Compose, Material3
- MVVM, Hilt, Navigation Compose (type-safe route)
- Retrofit, OkHttp, kotlinx.serialization, DataStore
- CameraX, Media3 ExoPlayer, Coil 3
- Firebase Cloud Messaging

## Architecture

- 기능 단위 멀티 모듈(`app` · `core:*` · `feature:*`) + MVVM 구조이며, 공통 Gradle 설정은 `build-logic` 으로 관리합니다.
- feature 모듈끼리는 서로 의존하지 않고, 화면 이동은 `app` 의 NavHost가 맡습니다.
- 친구 캘린더는 내 달력·하루 상세 화면을 읽기 전용으로 재사용합니다.

자세한 모듈 구성·route 규칙: [docs/MODULES.md](docs/MODULES.md)

## 디렉토리 구조

```text
FE_dev/
├── app/                      # 진입점(MainActivity), SetmonNavHost, FCM 푸시 처리
├── build-logic/              # 멀티 모듈 공통 Gradle Convention Plugins
├── core/
│   ├── model/                # 도메인 모델(User, MyProfile, Friend, CalendarDaySummary, DayDetail, KoreaDate)
│   ├── designsystem/         # 테마(Color, Dimens, Theme, Type) 및 공통 Compose 컴포넌트
│   ├── network/              # ServerClient, JWT 인터셉터, 도메인별 API/RemoteDataSource (auth, calendar, clip, friend, user, vlog)
│   └── data/                 # Repository 구현체, DayCoverStore(cover/), MediaStoreVlogSaver(media/)
├── feature/
│   ├── auth/                 # 스플래시(BrandIntroScreen), 로그인, 회원가입, 권한
│   ├── calendar/             # 월간 캘린더, 친구 북마크 탭(BookmarkStack), 이미지 저장
│   ├── capture/              # CameraX 2초 녹화, 커버 선택, ClipUploader(data/), CaptureModule(di/)
│   ├── day/                  # 일별 상세, Media3 ExoPlayer 재생(DayPlayer)
│   ├── friend/               # 친구 요청/수락/목록
│   └── mypage/               # 프로필, 친구 코드, 알림 설정
├── docs/MODULES.md
├── gradle/libs.versions.toml
└── setmon.apk
```

## Getting Started

### 요구 사항

- Android Studio (AGP 9.3, Gradle 9.5)
- JDK 11 이상
- minSdk 26 / targetSdk 37

### 실행

1. 저장소를 clone 한 뒤 Android Studio로 엽니다. (**경로에 한글·공백이 없어야 합니다**)
2. `local.properties` 에 서버 주소를 적습니다. 없으면 에뮬레이터 기준 내 PC(`http://10.0.2.2:8080/`)로 연결됩니다.
   ```properties
   setmon.apiBaseUrl=http://<서버 주소>:8080/
   ```
3. 푸시 알림을 쓰려면 Firebase의 `google-services.json` 을 `app/` 에 넣습니다. (git에 올리지 않음, 없어도 빌드·실행은 됨)
4. Gradle sync 후 에뮬레이터나 기기에서 실행합니다.

## Team

| 이름 | 담당 |
|------|------|
| 신지후 | UI/UX 디자인, 로그인·회원가입, 달력, 하루 상세, 친구, 마이페이지, 푸시 알림 처리 |
| 장성환 | 촬영 모듈(`feature:capture`) — CameraX 2초 녹화, 대표 프레임 선택, S3 업로드 |

## License

[MIT License](LICENSE)
