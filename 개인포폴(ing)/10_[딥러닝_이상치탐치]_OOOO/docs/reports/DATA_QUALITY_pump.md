# 데이터 품질 보고: Pump Sensor Data

| 항목 | 결과 | 처리 |
| :-- | :-- | :-- |
| 크기 | 220,320 × 54 (센서 52 + timestamp + status) | — |
| 중복 행 / timestamp | 0 / 0 | 없음 |
| 시간 간격 | 전부 1분, 단조 증가 | 5분 평균으로 다운샘플 |
| inf / 음수 / 미래 시각 | 0 / 0 / 0 | 없음 |
| sensor_15 | 100% 결측 | 삭제 |
| sensor_50 | 35% 결측 (4~6월 0%, 7월 72.5%, 8월 100%) | ffill(직전 값만 사용), 포함/제외 ablation (성능 차이 없음) |
| sensor_51 / sensor_00 | 7.0% / 4.6% 결측 | ffill |
| 라벨 | NORMAL 93.4%, RECOVERING 6.6%, BROKEN 7건 | NORMAL/PRE_FAIL(6h)/FAIL로 재정의 |
| 분포 | 대부분 왼쪽 꼬리(왜도 -1~-4), sensor_38~44 첨도 50~505 | RobustScaler + ±10 클리핑 (폴드 학습 구간으로만 fit) |
| 센서 중복 | |r|>0.9 쌍 70개 | AE/PCA 병목으로 압축 |
