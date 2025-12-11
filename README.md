# 🥗 Neat Diet Content

하루습관 다이어트 앱의 콘텐츠 데이터 저장소입니다.

## 📁 구조

```
neat-diet-content/
├── version.json            # 버전 정보
└── v1.0.0/
    ├── lifecycles.json     # 라이프사이클 목록
    ├── big-habits.json     # 큰 습관 목록
    └── neat-habits.json    # NEAT 습관 카드 목록
```

## 🔗 API 엔드포인트

GitHub Pages를 통해 제공됩니다:

- 버전 정보: `https://kavro691.github.io/neat-diet-content/version.json`
- 라이프사이클: `https://kavro691.github.io/neat-diet-content/v1.0.0/lifecycles.json`
- 큰 습관: `https://kavro691.github.io/neat-diet-content/v1.0.0/big-habits.json`
- NEAT 습관: `https://kavro691.github.io/neat-diet-content/v1.0.0/neat-habits.json`

## 📊 데이터 모델

### Lifecycle (라이프사이클)

사용자의 하루 전체 패턴을 정의하는 템플릿

- 직장인 (대중교통/자가용)
- 재택근무
- 학생

### BigHabit (큰 습관)

하루 중 특정 시간대나 상황을 나타내는 중간 계층

- 기상, 출근길, 오전 업무, 점심, 오후 업무, 퇴근길, 퇴근 후
- 일부는 **업그레이드 변형(Variants)** 지원

### NeatHabit (NEAT 습관)

가장 작은 실행 가능한 단위의 행동 카드

- 예: 다리 들기, 계단 이용, 물 마시기 등

## 🚀 새 버전 추가 방법

1. 새 폴더 생성: `v1.1.0/`
2. JSON 파일들 복사 및 수정
3. `version.json`의 `latest` 값 업데이트
4. 커밋 & 푸시

## 📝 라이선스

Private - 하루습관 다이어트 앱 전용
