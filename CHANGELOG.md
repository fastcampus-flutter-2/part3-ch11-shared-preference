# Changelog

## 2026-12-06

### 1. SDK 최신화
- **Flutter SDK**: `3.50.1` (stable)
- **Dart SDK**: `>=3.3.4 <4.0.0` -> `^3.14.0` (`3.14.0`)

### 2. 주요 패키지 업데이트 내역
| 패키지 | 기존 버전 | 변경 버전 | 비고 |
| --- | --- | --- | --- |
| `cupertino_icons` | `^1.0.6` (`1.0.8`) | `^2.0.0` (`2.0.0`) | 메이저 업그레이드 |
| `shared_preferences` | `^2.2.3` (`2.2.3`) | `^2.5.6` (`2.5.6`) | 최신 버전 업데이트 |
| `flutter_riverpod` | `^2.5.1` (`2.5.1`) | `^3.5.0` (`3.5.0`) | Riverpod 3.x 메이저 업그레이드 |
| `flutter_lints` (dev) | `^3.0.0` (`3.0.2`) | `^6.0.0` (`6.0.0`) | 최신 린트 규칙 적용 |

### 3. 코드 마이그레이션 및 플랫폼 설정 업데이트
- **테스트 코드 (`test/widget_test.dart`)**: `ProviderScope` 및 `SharedPreferences.setMockInitialValues`를 적용해 `sharedPreferenceProvider` 의존성을 주입하도록 보완
- **정적 분석 설정 (`analysis_options.yaml`)**: Flutter 3.50.1 환경에 맞게 빌드 및 플랫폼 디렉터리 제외 규칙 반영
- **Android 설정 (Gradle Kotlin DSL 마이그레이션)**:
  - Gradle Wrapper `7.6.3` -> `9.5.0`
  - Android Gradle Plugin `7.3.0` -> `9.3.1`, Kotlin `1.7.10` -> `2.4.20`
  - `settings.gradle`, `build.gradle`, `app/build.gradle` -> `.gradle.kts`로 전환
  - AGP 9 내장 Kotlin 적용 (`kotlin-android` 플러그인 제거 및 `kotlin.compilerOptions.jvmTarget = JVM_17`), `JavaVersion.VERSION_17` 적용
  - `compileSdk`, `targetSdk`, `minSdk`, `ndkVersion`을 `flutter.*` 속성으로 통일하고 기존 `applicationId` / `namespace` (`com.fastcampus.ch11_fastcampus_sf`) 유지
  - `android/gradle.properties`에서 더 이상 사용하지 않는 `android.enableJetifier=true` 제거
- **iOS 설정 (`ios/Podfile`)**: 최소 배포 타깃을 `platform :ios, '13.0'`으로 업데이트

### 4. 정적 분석 결과
- `flutter analyze`: **0 errors, 0 warnings** (2 info: Flutter 3.47+ `package:flutter/material.dart` deprecated 안내 유지)
