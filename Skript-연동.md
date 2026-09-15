# Skript 연동

BetterPets 는 [Skript](https://github.com/SkriptLang/Skript) 가 설치돼 있으면 자동으로 펫 관련 이벤트·표현식·효과·조건을 등록합니다. 별도 설정 없이 서버에 Skript 를 넣기만 하면 됩니다 — 없으면 조용히 꺼지고, 있으면 아래 구문을 바로 쓸 수 있습니다.

펫은 전부 **id(문자열, 예: `a1b2c3d4-...`)** 로 다룹니다. 이름(별명)은 언제든 바뀔 수 있어서 식별자로 쓸 수 없습니다. `/pet list` 로 앞 8자리를 확인할 수 있지만, Skript 쪽 표현식은 항상 **전체 id** 를 돌려줍니다.

## 예제

```
on pet obtain:
    send "%player% 가 %event-pet% 를 얻었습니다!" to console

on pet summon:
    send "%player% 가 %event-pet% 를 소환했습니다." to console

on pet dismiss:
    send "%player% 가 펫을 돌려보냈습니다." to console

on pet release:
    send "%player% 가 펫과 작별했습니다." to console

on pet feed:
    send "%player% 가 %event-pet% 에게 먹이를 줬습니다." to console

command /내펫:
    trigger:
        send "소환 중: %summoned pets of player%"
        send "보유: %owned pets of player%"
        if player has pet "phantom_normal":
            send "팬텀을 가지고 있네요."
        add pet "phantom_normal" to player
        remove pet "{_그펫의-id}" from player   # id 는 event-pet 등으로 미리 얻어둡니다
```

## 감지 (이벤트)

전부 `player` 로 누가 한 일인지, `event-pet` 표현식으로 그 펫의 id 를 줍니다.

| 구문 | 발생 시점 |
| --- | --- |
| `on pet obtain` | 알을 까거나 관리자가 지급해 **새 펫을 얻은 순간** |
| `on pet summon` | 펫을 **소환한** 순간 |
| `on pet dismiss` | 펫을 **소환 해제한** 순간 (퇴장·놓아주기 전 자동 해제도 포함) |
| `on pet release` | 펫과 **작별한**(`/pet release`, 영구 삭제) 순간. 소환 중이었다면 `on pet dismiss` 가 먼저 나갑니다 |
| `on pet feed` | 펫에게 **먹이가 실제로 반영된** 순간 (포만도가 꽉 차 거절된 경우는 제외) |

`on pet obtain` 은 알 우클릭과 관리자 지급(`/betterpets give`, `egg` 아이템)을 전부 잡습니다. "뽑기로 얻었을 때만" 가리고 싶다면 스크립트 안에서 따로 조건을 거셔야 합니다.

## 표현식

| 구문 | 뜻 |
| --- | --- |
| `event-pet` | 이벤트 안에서, 그 사건과 관련된 펫의 id (문자열) |
| `summoned pets of %player%` (= `%player%'s summoned pets`) | 지금 **소환 중인** 펫 id 목록 |
| `owned pets of %player%` (= `%player%'s pets`) | **보관함 전체**(소환 여부 무관) 펫 id 목록 |

## 효과 / 조건

| 구문 | 뜻 |
| --- | --- |
| `add pet %string% to %player%` | 그 **종류**(예: `phantom_normal`, `pets/*.yml` 의 id)의 펫 한 마리를 지급합니다 — `/betterpets give` 와 같은 경로입니다 |
| `remove pet %string% from %player%` | 그 **펫 id**(앞자리만 적어도 됩니다)를 가진 펫을 놓아줍니다 — `/pet release` 와 같은 경로라 **되돌릴 수 없습니다** |
| `%player% has pet %string%` (= `%player% doesn't have pet %string%`) | 그 **종류**를 하나라도 가졌거나, 그 **id** 를 가진 펫이 있으면 참 |

## 주의할 점

- `add`/`remove pet` 에 없는 종류 id 나 없는 펫 id 를 적으면 **조용히 아무 일도 하지 않습니다.** 콘솔 경고 없이 실패하므로, 먼저 `has pet` / `owned pets of` 로 확인하고 쓰는 편이 안전합니다.
- `remove pet` 은 `/pet release` 와 완전히 같은 경로를 탑니다 — 소환 중이면 먼저 해제되고, 설정된 보상이 있으면 지급되고, **되돌릴 수 없습니다.**
- 종류 id 는 `pets/*.yml` 의 파일 이름(=id), 펫 id 는 개체마다 하나씩 갖는 UUID 입니다. 둘을 헷갈리지 마세요 — `add pet`/`has pet` 은 종류 id, `remove pet` 은 펫 id 를 받습니다.

## 더 보기

- 명령어·권한·설정 전체: [docs/USAGE.md](https://github.com/qmftm/BetterPets/blob/main/docs/USAGE.md)
- 설계 근거: [docs/DESIGN.md](https://github.com/qmftm/BetterPets/blob/main/docs/DESIGN.md)
