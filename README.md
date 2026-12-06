# Binance Futures — S1-B 2x Live Dashboard

바이낸스 USDⓈ-M 선물 자동매매 봇 **`binance-quant-bot`**(CellDC 공폰 `SM-S918N`에서 가동)의 상태를
보여주는 **정적** 대시보드입니다. 빌드 과정 없이 `index.html` + JSON 만으로 GitHub Pages에서 동작합니다.

- 라이브: <https://kgy7247.github.io/solana-quant-dashboard/>
- 솔라나 퀀트 대시보드는 `solana.html` 로 아카이브했습니다(2026-12-04 이후 갱신 중단).

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 바이낸스 S1-B 2x 대시보드 (다크모드 · 반응형 · 60초 자동 갱신) |
| `binance_status.json` | 봇 `/bot/status` 를 **화이트리스트로 정제한** 공개 스냅샷 |
| `binance_history.json` | 평가자산 시계열(추이 그래프, 최대 2000점) |
| `solana.html` | 솔라나 퀀트 대시보드 아카이브 |
| `data/*` | (아카이브) 솔라나 봇의 매매 상태·전략·지갑 스냅샷 |

## 데이터 흐름

```
공폰 binance-quant-bot  ──/bot/status (Bearer CellDC 키)──▶  work/binance_quant_bot/push_dashboard.py
                                                                      │ 정제·비밀키 스캔
                                                                      ▼
                                                    binance_status.json / binance_history.json
                                                                      │ git commit & push
                                                                      ▼
                                                          GitHub Pages (정적 HTML+JSON)
```

**비밀키는 페이지·JSON 어디에도 들어가지 않습니다.** 스냅샷은 봇 응답에서 허용 필드만 골라
새로 만들고, 쓰기 전에 PEM·Bearer·긴 hex/base64 패턴을 다시 스캔해 하나라도 걸리면 실패합니다.
페이지는 공개 JSON만 `fetch` 하며, 조회 외의 봇 제어(pause/flatten/resume)는 하지 않습니다.

## 화면

- **총 평가자산** (USDC, KRW 토글) · 원금 $128.85 대비 손익 · 가용 잔고 · 평가자산 추이
- **회로차단기 안전선 $95.00** 까지의 여유($·%), 게이지, 마진/포지션 모드
- **전략 스펙 배지** — 4h Donchian 40 돌파 + BB 압축 ≤20%, 손절 2×ATR, 트레일 3×ATR, 리스크 1.5%, 총노출 2.0x, CROSSED 2x
- **보유 포지션** — 종목·방향·수량·진입가·마크가·손절/트레일·uPnL (0건이면 대기 표시)
- **7종목 스캔** — 종목별 BB폭 백분위(20% 기준선), 돌파 상태, ATR%, 40봉 고가까지 거리
- **체결·손익 내역**, **스캔 로그**, 마지막 스캔 / 다음 4시간봉 스캔 카운트다운

## 갱신

```bash
python3 /workspace/work/binance_quant_bot/push_dashboard.py            # 스냅샷 생성 + 푸시
python3 /workspace/work/binance_quant_bot/push_dashboard.py --no-push  # 파일만 갱신
```

파일을 갱신한 뒤 `git push` 까지 하므로, 페이지는 최대 60초 안에 새 스냅샷을 읽습니다.
