# Time of Day System Guide

## 개요

TTTK 프로젝트의 24시간 주기 시스템은 **TTTK_GameState**에서 중앙 관리되며, 델리게이트를 통해 다른 시스템에 시간 정보를 전달합니다.

---

## 핵심 구조

### 1. TTTK_GameState (시간 관리자)
- **역할**: 서버에서 시간을 업데이트하고 클라이언트에 복제
- **업데이트 주기**: 0.1초마다 시간 계산 (내부)
- **브로드캐스트 주기**: 0.5초마다 델리게이트 발생 (설정 가능)

### 2. TimeOfDayManager (라이팅 시스템)
- **역할**: 시간에 따라 Directional Light의 각도/밝기/색상 제어
- **구독**: `OnTimeOfDayChanged` 델리게이트

### 3. ClockWidget (UI 표시)
- **역할**: 현재 시간을 UI에 표시 (HH:MM 형식)
- **구독**: `OnTimeOfDayChanged` 델리게이트

---

## 시간 데이터 구조체

```cpp
USTRUCT(BlueprintType)
struct FTimeOfDayData
{
    GENERATED_BODY()

    // 현재 시간 (0.0 ~ 24.0)
    float TimeInHours;

    // 시 (0 ~ 23)
    int32 Hour;

    // 분 (0 ~ 59)
    int32 Minute;

    // 정규화된 시간 (0.0 ~ 1.0)
    float NormalizedTime;

    // 낮 시간 여부 (06:00 ~ 20:00)
    bool bIsDaytime;
};
```

---

## C++에서 시간 구독하기

### 1. 헤더 파일 (.h)

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TTTK_GameState.h"  // 필수!
#include "YourActor.generated.h"

UCLASS()
class UE_TTTK_API AYourActor : public AActor
{
    GENERATED_BODY()

protected:
    virtual void BeginPlay() override;
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

private:
    // 델리게이트 콜백 함수
    UFUNCTION()
    void OnTimeChanged(FTimeOfDayData TimeData);
};
```

### 2. 구현 파일 (.cpp)

```cpp
#include "YourActor.h"
#include "Kismet/GameplayStatics.h"

void AYourActor::BeginPlay()
{
    Super::BeginPlay();

    // GameState 가져오기
    ATTTK_GameState* GameState = Cast<ATTTK_GameState>(
        UGameplayStatics::GetGameState(this)
    );

    if (GameState)
    {
        // 델리게이트 구독
        GameState->OnTimeOfDayChanged.AddDynamic(this, &AYourActor::OnTimeChanged);
    }
}

void AYourActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    // 델리게이트 구독 해제
    ATTTK_GameState* GameState = Cast<ATTTK_GameState>(
        UGameplayStatics::GetGameState(this)
    );

    if (GameState)
    {
        GameState->OnTimeOfDayChanged.RemoveDynamic(this, &AYourActor::OnTimeChanged);
    }

    Super::EndPlay(EndPlayReason);
}

// 시간이 변경될 때마다 호출됨 (0.5초마다)
void AYourActor::OnTimeChanged(FTimeOfDayData TimeData)
{
    UE_LOG(LogTemp, Log, TEXT("현재 시간: %02d:%02d"), TimeData.Hour, TimeData.Minute);

    // 낮/밤 구분
    if (TimeData.bIsDaytime)
    {
        // 낮 시간 로직
    }
    else
    {
        // 밤 시간 로직
    }
}
```

---

## 블루프린트에서 시간 구독하기

### 1. GameState 레퍼런스 가져오기
- **노드**: `Get Game State` → `Cast to TTTK_GameState`

### 2. 델리게이트 바인딩
- **Event BeginPlay**에서:
  - `Assign On Time Of Day Changed` 노드 사용
  - 커스텀 이벤트 연결

### 3. 시간 데이터 사용
- 바인딩된 이벤트에서 `FTimeOfDayData` 구조체를 받아 사용
- `Break TimeOfDayData` 노드로 개별 값 추출

---

## 시간 관련 API

### GameState 함수

```cpp
// 현재 시간 가져오기 (float)
float GetCurrentTimeOfDay() const;
// 예: 14.5 (14시 30분)

// 현재 시간 가져오기 (시/분)
void GetCurrentTime(int32& OutHour, int32& OutMinute) const;

// 낮 시간인지 확인 (06:00 ~ 20:00)
bool IsDaytime() const;

// 시간 설정 (디버깅용, 서버만 가능)
void SetTimeOfDay(float NewTime);
```

### 사용 예시

```cpp
ATTTK_GameState* GameState = Cast<ATTTK_GameState>(
    UGameplayStatics::GetGameState(this)
);

if (GameState)
{
    // 현재 시간 확인
    float CurrentTime = GameState->GetCurrentTimeOfDay();

    // 시/분으로 확인
    int32 Hour, Minute;
    GameState->GetCurrentTime(Hour, Minute);

    // 낮/밤 확인
    if (GameState->IsDaytime())
    {
        // 낮 로직
    }
}
```

---

## 디버깅 & 콘솔 명령어

### 1. 시간 설정
```
Time.Set 12.5
```
- 현재 시간을 12시 30분으로 설정
- 범위: 0.0 ~ 24.0
- **서버에서만 실행 가능** (리슨 서버/데디케이티드 서버)

### 2. 사용 예시
```
Time.Set 6     // 06:00 (일출)
Time.Set 12    // 12:00 (정오)
Time.Set 18    // 18:00 (일몰)
Time.Set 0     // 00:00 (자정)
```

### 3. PIE (Play In Editor)에서 테스트
1. 멀티플레이어 설정: **Net Mode = Listen Server**
2. 플레이 시작
3. ` 키로 콘솔 열기
4. `Time.Set [시간]` 입력

---

## TimeOfDayManager 설정

### 블루프린트 설정 항목

#### Lighting
- **Sun Light**: Directional Light 액터 할당 (필수)

#### Time Settings
- **Day Start Time**: 낮 시작 (기본: 6.0)
- **Dusk Start Time**: 황혼 시작 (기본: 17.0)
- **Night Start Time**: 밤 시작 (기본: 19.0)
- **Dawn Start Time**: 새벽 시작 (기본: 5.0)

#### Sun Settings
- **Sun Intensity**: 태양 밝기 (기본: 10.0)
- **Sunrise Color**: 일출 색상
- **Noon Color**: 정오 색상
- **Sunset Color**: 일몰 색상

#### Moon Settings
- **Moon Intensity**: 달 밝기 (기본: 0.6)
- **Moon Color**: 달 색상

#### Transition Settings
- **Transition Duration**: 황혼/새벽 지속 시간 (기본: 2.0)
- **Reset Fade Duration**: 전환 페이드 시간 (기본: 0.5)

---

## 멀티플레이어 지원

### 자동 복제
- **서버**: 시간 계산 및 업데이트
- **클라이언트**: 서버로부터 시간 복제 받음
- **델리게이트**: 서버/클라이언트 모두에서 자동 브로드캐스트

### 주의사항
- `SetTimeOfDay()`는 **서버에서만** 실행 가능
- 클라이언트에서 호출 시 경고 로그 출력
- 델리게이트 구독은 서버/클라이언트 **모두** 필요

---

## 일반적인 사용 사례

### 1. 시간대별 NPC 행동 변경

```cpp
void AMyNPC::OnTimeChanged(FTimeOfDayData TimeData)
{
    if (TimeData.Hour >= 22 || TimeData.Hour < 6)
    {
        // 22:00 ~ 06:00: 수면
        GoToSleep();
    }
    else if (TimeData.Hour >= 9 && TimeData.Hour < 18)
    {
        // 09:00 ~ 18:00: 작업
        StartWorking();
    }
}
```

### 2. 시간대별 상점 개방

```cpp
void AShop::OnTimeChanged(FTimeOfDayData TimeData)
{
    bIsOpen = (TimeData.Hour >= 9 && TimeData.Hour < 21);
}
```

### 3. 날씨 시스템 연동

```cpp
void AWeatherSystem::OnTimeChanged(FTimeOfDayData TimeData)
{
    // 새벽 시간대에 안개 생성
    if (TimeData.Hour >= 5 && TimeData.Hour < 7)
    {
        SpawnMorningFog(TimeData.NormalizedTime);
    }
}
```

---

## 문제 해결

### Q: 델리게이트가 호출되지 않아요
**A**: 다음을 확인하세요:
1. `TTTK_GameState`가 GameMode에 설정되어 있는지
2. `UFUNCTION()` 매크로가 콜백 함수에 있는지
3. `BeginPlay`에서 `AddDynamic()` 호출했는지
4. `EndPlay`에서 `RemoveDynamic()` 호출했는지

### Q: 클라이언트에서 시간이 동기화되지 않아요
**A**: GameState의 복제가 자동으로 처리됩니다. 네트워크 설정을 확인하세요.

### Q: 시간 설정이 안 돼요
**A**: `Time.Set`은 서버에서만 실행됩니다. PIE에서는 "Net Mode: Listen Server"로 설정하세요.

---

## 추가 참고

### 관련 파일
- `TTTK_GameState.h/cpp`: 시간 시스템 핵심
- `TimeOfDayManager.h/cpp`: 라이팅 시스템
- `ClockWidget.h/cpp`: UI 예제

### 시간 설정
- **TimeScale**: 시간 배율 (기본: 120 = 현실 1초 = 게임 2분)
- **DefaultStartTime**: 게임 시작 시간 (기본: 8.0 = 08:00)
- **BroadcastInterval**: 델리게이트 발생 주기 (기본: 0.5초)

---

**작성일**: 2025-10-19
**버전**: 1.0
