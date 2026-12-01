# hr-collector

채용 공고 수집 작업만 돌리는 저장소입니다 (GitHub Actions).

- 코드와 모은 자료는 비공개 저장소에 있습니다. 여기 있는 작업이 그걸 받아서 돌리고, 결과를 다시 그쪽에 올립니다.
- 공개 화면(묶은 숫자)은 [hr-dashboard](https://humgut1.github.io/hr-dashboard/) 에 있습니다.

| 작업 | 언제 (한국 시간) |
|---|---|
| daily.yml 한국 공고 | 매일 10시 · 20시 (+ 외부 예약) |
| us-daily.yml 미국 공고 | 매일 07시 |
| warn.yml 미국 WARN | 매일 08:30 |
| h1b.yml H-1B | 월요일 09시 |
| health.yml 점검 | 매일 15시 |
| raw-archive.yml 원문 한 달치 보관 | 매달 1일 10시 |
