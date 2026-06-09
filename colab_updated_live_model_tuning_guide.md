# Colab Updated Live Model Tuning Guide

## 실행 파일

- 새 튜닝 비교 노트북: `colab_updated_live_model_tuning_comparison.ipynb`
- 기준 프로젝트 입력: Colab에 업로드한 `DeepLearning.zip`
- API 키 입력 방식: Colab Secret `SEOUL_RT_API_KEY`

## 실험 공통 조건

- Base 모델은 기존 과거 데이터 기반 MLP를 사용한다.
- Correction 모델은 서울 실시간 도시데이터 API snapshot으로 만든 `data/correction_infer_live_sequence.csv`를 사용한다.
- API는 실험마다 다시 호출하지 않고 한 번만 호출한다.
- 모든 실험은 같은 live sequence, 같은 seed, 같은 평가 방식을 사용한다.
- 기본 파이프라인 파일은 매 실험마다 원본으로 복원한 뒤 설정값만 바꿔 실행한다.

## 실험별 비교 포인트

- `B00_baseline_original`: 새 기본 프로젝트 코드의 원본 설정. 모든 개선율의 기준선이다.
- `T01_mlp_lstm_balanced`: MLP와 LSTM을 함께 중간 규모로 키운 실험이다.
- `T02_large_mlp_lstm`: Base MLP 표현력을 크게 키웠을 때의 효과를 본다.
- `T03_large_mlp_large_lstm`: MLP와 LSTM 용량을 모두 키웠을 때의 효과를 본다.
- `T04_regularized_joint`: 큰 모델에 dropout, weight decay, patience를 강화해 과적합 완화를 확인한다.
- `T05_low_lr_joint`: 큰 모델에서 낮은 learning rate가 안정성과 성능에 주는 영향을 본다.
- `T06_deeper_lstm`: LSTM depth를 늘려 실시간 correction 시계열 반영력이 개선되는지 확인한다.
- `T07_base_weighted`: 최종 점수에서 과거 데이터 기반 Base MLP 비중을 높인다.
- `T08_correction_weighted`: 최종 점수에서 실시간 Correction LSTM 비중을 높인다.

## Precision 지표 해석

- 기존 `Precision@100`은 평가 가능한 grid 수가 100보다 작으면 전체 후보를 거의 모두 포함해 포화될 수 있다.
- 최신 노트북은 실험 실행 시 파이프라인을 임시 패치해 `Precision@5`, `Precision@10`, `Top-20% Precision`을 추가 계산한다.
- 대표 precision 컬럼인 `final_precision`은 보고서 혼동을 줄이기 위해 `Precision@5` 값을 사용한다.
- 랭킹은 `Spearman -> Precision@5 -> Precision@10 -> RMSE` 순으로 정렬한다.

## 생성 결과 파일

- `updated_live_model_tuning_summary.csv`: 전체 실행 상태와 주요 산출물 존재 여부, `Precision@5/10/Top20%`
- `updated_live_model_tuning_ranked.csv`: 평가 가능한 실험만 Spearman, Precision@5, Precision@10, RMSE 기준으로 정렬
- `updated_live_model_tuning_report_table.csv`: 보고서용 비교표와 baseline 대비 개선율
- `updated_live_model_tuning_api_metadata.json`: 실시간 API snapshot row 수, grid 수, feature 컬럼 정보
- `outputs_updated_live_tuning_comparison/<experiment>/`: 실험별 로그, `metrics_summary.json`, `final_scores.csv`, `final_score_heatmap.png`

## 보고서 작성 시 주의

- `status=ok`인 실험만 성능 개선 비교에 사용한다.
- `status=prediction_only`는 실시간 예측 산출물은 만들었지만 정답 매칭이 안 된 경우이므로 성능표에서 분리한다.
- `evaluation_match_mode=grid_id`라면 실시간 timestamp 직접 매칭이 아니라 grid 단위 정답 평균과 비교한 결과임을 보고서에 명시한다.
- 성능 개선은 `updated_live_model_tuning_report_table.csv`의 `*_delta_vs_baseline`과 `*_improvement_pct_vs_baseline` 컬럼을 사용한다.
- `Precision@100`은 참고용으로만 보고, 주요 상위권 비교는 `Precision@5`, `Precision@10`, `Top-20% Precision`을 사용한다.
