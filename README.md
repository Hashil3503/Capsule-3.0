# Capsule

> **처방전 사진을 찍어 약을 등록하고, 복약 알람·약품 정보·챗봇 상담까지 한 앱에서 관리하는 Android 복약 관리 앱**  
> 처방전 관리, 복약 알람, 혈당/혈압 기록(1차)으로 복약 순응도를 높이고 약물 오남용을 줄이는 것이 목표입니다.

| 항목 | 내용 |
| :--- | :--- |
| **진행 기간** | 1차 2024.11.09 \~ 2025.05.20 · 2차 2025.09.16 \~ 2025.12.01 |
| **팀 구성** | 1차 4명 → 3명(중도 결원), 2차 5명 |
| **내 역할** | 1차(팀장): DB 설계·구축, 팀원 모듈 병합, 처방전 관리, 혈당/혈압 관리, 트러블슈팅 / 2차: DB 재설계, 약품 정보 조회 개선(e약은요 API), 챗봇 성능 개선, 비밀번호 설정 |
| **배포 링크** | 없음 — 테스트 목적 설계로 API 키가 앱에 내장되는 구조라 릴리즈·배포하지 않고 소스 코드만 공개합니다 |
| **관련 문서** | [2차 저장소(Capsule-3.0)](https://github.com/Hashil3503/Capsule-3.0) · [버전별 패치 노트](./PATCH_NOTES.md) · [1차 저장소(Capsule)](https://github.com/Hashil3503/Capsule) |

---

## 1. 실행 화면 및 배포 링크

API 키가 앱에 내장되는 구조라 키 유출을 막기 위해 릴리즈·배포하지 않았습니다. 실행 화면으로 대체합니다.

| 로그인(비밀번호) | 기본 알람 시간대 설정 |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/6316676a-f20b-4f74-b8c2-2fef234199eb" alt="로그인 화면" /> | <img src="https://github.com/user-attachments/assets/b48baf22-a2c9-4848-9788-733dd6e82dff" alt="설정에서 기본 알람 시간대 설정" /> |

| 처방전 인식 | 처방전 조회 |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/91300bfd-94d8-4d40-a918-0f81d7378992" alt="처방전 인식" /> | <img src="https://github.com/user-attachments/assets/9102c261-72ae-4b3d-8382-ebe0dedea257" alt="처방전 조회" /> |

| 복약 알람 자동 설정 |
| :---: |
| <img src="https://github.com/user-attachments/assets/1511ff1d-ce9a-4f12-b0b7-f1045b765d1a" alt="복약 알람 자동 설정" /> |

| 챗봇 · 약품 도감 |
| :---: |
| <img src="https://github.com/user-attachments/assets/ea4a07e0-c172-4368-90e7-9cc3aebaf139" alt="챗봇과 약품 도감" /> |

---

## 2. 프로젝트 요약 (문제 · 내가 한 일 · 결과)

### 1차 — 캡스톤디자인 (2024.11 \~ 2025.05, 4명 → 3명, 팀장)

- **문제**: 처방받은 약의 이름·복용법·주의사항을 환자가 처방전 종이만 보고 챙기기 어렵고, 약 정보를 하나씩 손으로 입력해 관리하는 것도 번거롭습니다. 처방전 사진 한 장으로 약을 등록하고, 약 정보 조회·복약 알람·건강 기록을 한 앱에서 하는 것이 목표였습니다.
- **내가 한 일**: 팀장으로서 DB 설계·구축, 팀원 모듈(OCR·챗봇·복약 알람) 병합, 트러블슈팅을 맡았고, 처방전 관리와 혈당/혈압 관리 기능을 직접 구현했습니다.
  - **DB 설계·구축**: Room(SQLite)으로 처방전–의약품 N:M 구조를 설계하고, 외래키 CASCADE로 처방전을 지우면 하위 약품이 함께 지워지도록 했습니다.
  - **처방전 관리**: OCR로 추출한 약품명으로 입력 폼을 자동 생성하고, 정규표현식으로 약품명을 정규화해 DB 조회 매칭을 높였습니다. 복용 일수·약품별 메모·부작용 기록과 빈 값 검증도 구현했습니다.
  - **혈당/혈압 관리**: 날짜·시간을 지정한 기록 CRUD, 비정상 수치 빨간색 표시, 외부 라이브러리 없이 `Canvas`로 그린 월별 추이 그래프를 만들었습니다. 그래프는 원래 다른 팀원이 맡았던 부분인데, 그 팀원이 중도에 빠지면서 이어받아 완성했습니다.
  - **병합·트러블슈팅**: 알람 모듈 병합 후 백그라운드 미작동, 약품명 입력 시 키보드 버벅임(DB I/O 병목) 등을 해결했습니다.
- **결과**: 처방전 인식·약 정보 조회·복약 알람·혈당/혈압 관리·QnA 챗봇을 갖춘 앱을 기한 안에 완성했습니다. 진행 중 팀원 1명이 빠지자 우선순위를 다시 정해 생리 달력 기능을 제외했고, 목적에서 벗어난 위치 기반 서비스도 팀 회의로 뺐습니다.

### 2차 — 블렌디드 매시업 (2025.09 \~ 2025.12, 5명)

- **문제**: 1차 버전은 약품 정보를 직접 모아 넣은 로컬 DB에서만 찾아서 조회되지 않는 약이 많았고, 데이터를 모으는 데도 품이 들었습니다. 챗봇은 사설 서버의 로컬 LLM에 의존해 추론 성능과 응답 속도가 아쉬웠습니다. 그 밖에 UI 가독성, 알람을 매번 직접 맞춰야 하는 번거로움, 꾸준한 복약을 위한 동기 부여가 과제였습니다.
- **내가 한 일**: DB 재설계, 약품 정보 조회 개선, 챗봇 성능 개선, 비밀번호 설정 기능을 맡았습니다.
  - **DB 재설계**: `Medication` 테이블을 식약처 e약은요 API 응답 필드에 맞춰 바꾸고 기존 약품 테이블(`MedicineTable`)을 없앴습니다. 자동 알람과 약품 도감을 위한 `DefaultAlarmSet`, `MedicineDex` 테이블을 추가했습니다.
  - **약품 정보 조회**: 로컬 DB 검색을 e약은요 API 실시간 호출로 바꾸고, 네트워크 지연에 앱이 멈추지 않도록 백그라운드 스레드에서 호출했습니다.
  - **챗봇**: 사설 서버 방식을 OpenAI API(gpt-4o-mini) 호출로 바꾸고, 인증 헤더 주입·타임아웃 조정·메시지 모델 리팩토링·실패 응답 로깅을 적용했습니다. 또 질문에서 약품명을 추출해 e약은요 API로 먼저 조회하고, 그 결과를 프롬프트에 넣어 공식 정보에 근거해서만 답하도록 했습니다(RAG).
  - **비밀번호 설정**: `EncryptedSharedPreferences`에 해시로 저장하고, 변경 시 기존 비밀번호를 먼저 확인하게 했습니다.
- **결과**: 약품 정보 조회 범위가 직접 모은 데이터에서 공공데이터 전체로 넓어졌고, 약품 데이터를 따로 모을 필요가 없어졌습니다. 팀원들의 약품 도감·리워드·자동 알람·UI 개선과 합쳐 2차 버전을 완성했습니다. *(응답 속도 등 성능 수치는 측정·기록하지 않았습니다.)*

---

## 3. 시스템 구조 및 내 역할

### 전체 구조 (요약)
- 화면(Activity) → Repository(백그라운드 스레드) → DAO → Room(SQLite) 구조
- 외부 연동: ML Kit OCR(처방전 인식), 식약처 e약은요 API(약품 정보·낱알 이미지), OpenAI API(챗봇)
- 알람: AlarmManager → AlarmReceiver → AlarmForegroundService → AlarmStopActivity

### 역할 및 기여 범위

| 구분 | 내용 | 코드 위치 / 증빙 링크 |
| :--- | :--- | :--- |
| **내가 맡은 부분** | Room DB 설계·구축(엔티티/DAO/Repository, 처방전-의약품 N:M), 처방전 등록·조회·수정·삭제, e약은요 API 연동과 약품명 정규화, 챗봇 OpenAI API 전환, 비밀번호 설정·암호화 저장(2차), 혈당/혈압 관리와 Canvas 그래프(1차) | [`DB.java`](./app/src/main/java/com/example/myapplication/DB.java) · [`CommonMethod.java`](./app/src/main/java/com/example/myapplication/CommonMethod.java) · [`AddPrescriptionActivity.java`](./app/src/main/java/com/example/myapplication/AddPrescriptionActivity.java) · [`ChatBotActivity.java`](./app/src/main/java/com/example/myapplication/ChatBotActivity.java) · [`PasswordSecurityHelper.java`](./app/src/main/java/com/example/myapplication/PasswordSecurityHelper.java) |
| **팀이 함께 한 부분** | 복약 알람(알람 모듈 병합 후 백그라운드 미작동 수정, 포그라운드 서비스, 기본 시간대 기반 자동 알람), OCR 모듈 병합 | [`AlarmForegroundService.java`](./app/src/main/java/com/example/myapplication/AlarmForegroundService.java) · [`SetDefaultAlarmActivity.java`](./app/src/main/java/com/example/myapplication/SetDefaultAlarmActivity.java) · [`OCRActivity.java`](./app/src/main/java/com/example/myapplication/OCRActivity.java) |
| **팀원이 만든 부분** | 리워드·상점, 약품 도감 기본 구조, UI/UX 개선 *(내 기여: 병합 후 도감 낱알 이미지 표시, 처방전 등록 시 도감 자동 등록 연동, 하단 네비게이션 겹침 수정)* | [`MedicineDexDetailActivity.java`](./app/src/main/java/com/example/myapplication/MedicineDexDetailActivity.java) · [`ShopActivity.java`](./app/src/main/java/com/example/myapplication/ui/ShopActivity.java) |
| **내가 바꾸거나 더한 부분** | 키보드 입력 지연 해결(인메모리 처리), 약품명 정규표현식 정규화, 대용량 DB 초기화 로딩 오버레이 | [`ResultActivity.java`](./app/src/main/java/com/example/myapplication/ResultActivity.java) · [`CommonMethod.java`](./app/src/main/java/com/example/myapplication/CommonMethod.java) |

> 혈당/혈압 관리와 GraphView는 1차 구현이며 2차(3.21)에서 정리되어 2차 저장소에는 코드가 남아 있지 않습니다. 1차 저장소에서 확인할 수 있습니다.  
> 생리 달력(1차 결원)과 위치 기반 서비스(팀 회의)는 범위 조정으로 제외했습니다.

### 내가 구현한 핵심 기능

1. **DB 설계·재설계 (Room)** — `Prescription`–`Prescription_View`–`Medication` N:M 구조와 `PRAGMA foreign_keys=ON`, CASCADE 삭제로 무결성을 보장했습니다. 2차에서는 `Medication`을 e약은요 응답 필드에 맞춰 개편하고 `MedicineTable`을 삭제했으며 `DefaultAlarmSet`, `MedicineDex`를 추가했습니다. ([`DB.java`](./app/src/main/java/com/example/myapplication/DB.java), [`Prescription_View.java`](./app/src/main/java/com/example/myapplication/Prescription_View.java))
2. **처방전 관리** — OCR 결과로 입력 폼을 동적 생성하고 자동완성, 복용 일수, 빈 값 검증, 처방전 일괄 삭제(약품이 모두 지워지면 처방전 자동 삭제)를 구현했습니다. ([`AddPrescriptionActivity.java`](./app/src/main/java/com/example/myapplication/AddPrescriptionActivity.java), [`ViewDetailActivity.java`](./app/src/main/java/com/example/myapplication/ViewDetailActivity.java))
3. **약품 정보 조회 개선** — 로컬 DB 검색을 식약처 e약은요 API 실시간 호출로 교체했습니다. 네트워크 지연으로 앱이 멈추지 않도록 백그라운드 스레드에서 호출하고, 자동완성 이름은 정규화한 뒤 질의해 API 이름과의 불일치를 줄였습니다. 글자마다 호출하면 API 트래픽 소모가 커서 등록 버튼을 누를 때만 질의합니다. ([`CommonMethod.java`](./app/src/main/java/com/example/myapplication/CommonMethod.java))
4. **챗봇 성능 개선** — 사설 서버 로컬 모델 방식에서 OpenAI API(gpt-4o-mini)를 Retrofit으로 호출하도록 바꾸고, 인증 헤더 주입, `readTimeout` 300초, `ChatMessage`(`isUser`, `final`) 리팩토링, 실패 응답 JSON 로깅을 적용했습니다. 약 정보를 지어내는 환각을 줄이기 위해 질문에서 약품명 후보를 추출(`extractPotentialDrugNames`)해 e약은요 API로 먼저 조회하고, 결과를 `[참고 의약품 정보]`로 시스템 프롬프트에 넣어 그 정보에만 근거해 답하고 모르면 의사·약사 상담을 안내하도록 했습니다(RAG). ([`ChatBotActivity.java`](./app/src/main/java/com/example/myapplication/ChatBotActivity.java), [`ChatMessage.java`](./app/src/main/java/com/example/myapplication/ChatMessage.java))
5. **비밀번호 설정** — `EncryptedSharedPreferences`+`MasterKey(AES256_GCM)`에 SHA-256 해시로 저장하고, 변경 시 기존 비밀번호를 먼저 검증합니다. 인증 다이얼로그는 `setCancelable(false)`로 우회를 막고 취소하면 앱을 종료합니다. ([`PasswordSecurityHelper.java`](./app/src/main/java/com/example/myapplication/PasswordSecurityHelper.java), [`LoginManager.java`](./app/src/main/java/com/example/myapplication/LoginManager.java))
6. **(1차) 혈당/혈압 관리** — 날짜·시간 지정 CRUD, 비정상 수치 빨간색 표시, 외부 라이브러리 없이 `Canvas`/`Paint`로 그린 가로 스크롤 `GraphView`를 구현했습니다.

---

## 4. 기술 스택과 선택한 이유

| 영역 | 기술 | 선택한 이유 |
| :--- | :--- | :--- |
| **Platform** | Android, Java | 처방전 촬영이 핵심이라 카메라 활용이 쉬운 Android 선택, 언어는 Kotlin 경험자가 없어 팀원 모두 다룰 수 있는 Java 선택 |
| **Database** | Room(SQLite) | 별도 서버 없이 가볍게 기기 내에 저장하려고 SQLite 선택, 접근 라이브러리는 Android 공식 권장인 Room 사용 |
| **Network** | Retrofit2·OkHttp(챗봇), HttpURLConnection(e약은요), Gson | 챗봇은 JSON 요청·응답 변환과 타임아웃·인증 헤더 설정이 필요해 Retrofit+OkHttp로 호출, e약은요는 단순 GET 조회라 기본 HttpURLConnection으로 호출 |
| **외부 API** | e약은요(식약처), OpenAI gpt-4o-mini, ML Kit OCR+CameraX | 직접 모은 로컬 약품 데이터의 한계를 공공데이터로 보완, 로컬 LLM의 속도·성능 한계를 API로 해결 |
| **보안** | Jetpack Security(`EncryptedSharedPreferences`, `MasterKey`), SHA-256 | 평문 SharedPreferences 대신 Keystore 기반 암호화 저장 |
| **기타** | Glide, OpenCSV | 낱알 이미지 로딩, 자동완성용 약품명 CSV 파싱 |

---

## 5. 문제와 해결 (트러블슈팅)

### 사례 1. 약품명 입력 시 키보드 입력 버벅임 (DB I/O 병목)
- **문제**: OCR 결과 화면(`ResultActivity`)에서 약품 이름을 입력할 때 키보드 입력이 심하게 버벅였습니다.
- **원인 분석**: 글자를 입력할 때마다 자동완성을 위해 DB에 직접 접근하고 있었습니다 (1.95 패치 기록).
- **내가 한 일 (판단 이유)**: 약품명 데이터를 메모리에 올려 두고 입력 시에는 메모리에서 조회하도록 바꿨습니다. 이후 자동완성용 테이블은 Room으로 재구축하고 앱 최초 실행 시 1회만 저장하며, 저장 중에는 로딩 바로 화면 조작을 막았습니다(1.97, 1.98).
- **결과 (측정 방법 포함)**: 버벅임이 사라진 것을 실기기에서 확인했습니다. *(응답 시간 수치는 측정하지 않았습니다.)*
- **관련 기록**: [패치 노트 1.95\~1.98](./PATCH_NOTES.md)

### 사례 2. 처방전 삭제 시 CASCADE 미작동과 빈 처방전 잔존
- **문제**: 의약품 레코드를 삭제해도 연결된 `prescription_view`가 함께 삭제되지 않았고, 약품을 모두 지워도 처방전 레코드가 간헐적으로 남았습니다(1.3, 1.73).
- **내가 한 일**: 외래키 활성화(`PRAGMA foreign_keys=ON`)와 코드상 명시적 동시 삭제를 적용하고, 약품이 없으면 처방전을 자동 삭제하며 처방전 일괄 삭제 버튼을 추가했습니다.
- **결과**: 패치 기록상 해당 오류가 해결되었습니다.

---

## 6. 직무별 상세 자료

<details>
<summary><b>[Android] ERD · DB 구조 · 외부 API · 실행 환경</b></summary>

**ERD (Room, 2차 기준)**

<p align="center">
  <img src="https://raw.githubusercontent.com/Hashil3503/Capsule-3.0/main/docs/images/erd.png" width="900" alt="Capsule 데이터베이스 ERD" />
</p>

- **테이블 구성 (Room, 2차 기준)**
  - `prescription`(id, date, duration) — 처방전
  - `medication`(id, itemName, entpName, itemSeq, 효능·용법·주의사항 등 e약은요 필드) — 처방 약품
  - `prescription_view`(id, prescription_id FK, medication_id FK, CASCADE) — 처방전-약품 N:M
  - `medicineName`(id, name) — 자동완성용 약품명
  - `defaultAlarmSet`(id, hour, min) — 기본 알람 시간대
  - `medicine_dex_table`(id, medicineName, addedDates, imageUri) — 약품 도감
- **외부 API**: e약은요 `getDrbEasyDrugList`(약품 정보·낱알 이미지), OpenAI `v1/chat/completions`(gpt-4o-mini)
- **정합성 기준**: 외래키 CASCADE, 빈 값 저장 차단, 과거 시간 알람 등록 차단, DB 접근은 백그라운드 스레드에서 수행

</details>

---

## 7. 실행 방법

### 사전 요구사항
- Android Studio, JDK 11, Android 7.0(API 24) 이상 기기 또는 에뮬레이터
- 공공데이터포털 e약은요 API 키, OpenAI API 키

### 1) 저장소 클론
```bash
git clone https://github.com/Hashil3503/Capsule-3.0.git
cd Capsule-3.0
```

### 2) 설정 파일 생성 및 API 키 입력
`gradle.properties`는 API 키가 들어가는 파일이라 저장소에서 제외했습니다. 템플릿을 복사해 만든 뒤 키를 입력합니다. 이 파일에는 AndroidX 사용 설정 등 빌드에 필요한 값도 들어 있어, 만들지 않으면 빌드되지 않습니다. *(실제 키는 커밋하지 않습니다.)*

```bash
cp gradle.properties.example gradle.properties
# gradle.properties의 OPENAI_API_KEY, MED_SEARCH_API_KEY 값 입력
```

`app/build.gradle.kts`가 이 값을 읽어 `resValue`로 앱에 주입합니다.

| 변수명 | 설명 | 필수 여부 |
| :--- | :--- | :---: |
| `OPENAI_API_KEY` | OpenAI API 키(챗봇) | Y |
| `MED_SEARCH_API_KEY` | 공공데이터포털 e약은요 API 키 | Y |

### 3) 실행 및 테스트
```bash
./gradlew assembleDebug      # 빌드 (Android Studio에서 Run으로 실행해도 됨)
./gradlew test               # 단위 테스트 (기본 예제 테스트만 있음)
```

---

## 8. 한계와 다음 계획

- **현재 한계**: SQLite 로컬 DB만 사용해 백업·동기화가 안 됩니다. API 키를 `gradle.properties`→`resValue`로 앱에 넣어 배포 시 키 탈취 위험이 있습니다. 스토어에 배포하지 않았고 자동화 테스트가 거의 없습니다.
- **다음 계획**: MariaDB 등 외부 DBMS와 서버를 두어 데이터 백업·동기화를 지원하고, API 요청을 대행하는 프록시 서버를 두어 키를 앱에서 분리합니다.
