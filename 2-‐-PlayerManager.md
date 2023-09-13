# 📌 PlayerManager
**🎇 Managed by 김광수**

- PlayerManager는 플레이어를 생성하고 관리하는 기능을 담당합니다.

## 📜 Code Summary
<details>


- PlayerType Enum
  - 플레이어의 유형을 정의하는 열거형입니다.
  - 각 플레이어를 대표하는 상수 값을 가지고 있습니다.

- Awake() 
  - PlayerManger의 인스턴스를 생성합니다.
  - 플레이어 매니저의 인스턴스를 설정하여, 다른 스크립트에서 PlayerManager에 접근할 수 있게됩니다.
  
- CreatePlayer()
  - 지정된 유형의 플레이어를 생성합니다.
  - 미리 지정된 플레이어 Prefab을 가져와 인스턴화합니다. 
  - 인스턴스화된 GameObject에 Player 컴포넌트를 추가합니다.
  - 이후 해당 컴포넌트를 반환합니다.
</details>


## 💻 Code
<details>
<summary>PlayerManager.cs</summary>

```cs
using UnityEngine;

public enum PlayerType
{
    ZombiePlayer1,
    ZombiePlayer2,
    SkelletionPlayer1,
    SkelletionPlayer2,
    MonsterPlayer,

}
public class PlayerManager : MonoBehaviour
{
    public static PlayerManager Instance { get; private set; }

    [SerializeField] private GameObject[] playerPrefabs = new GameObject[5];

    public Player player{  get; private set; }

    private void Awake()
    {
        if (Instance == null) Instance = this;
    }

    public Player CreatePlayer(PlayerType type)
    {
        GameObject go = Instantiate(playerPrefabs[(int)type]);
        player = go.GetComponent<Player>();
        return player;
    }
}

```
</details>



### ✔️ Player
- 플레이어 캐릭터를 정의하며, 캐릭터의 체력, 이동 속도, 공격 및 피해 관련 동작을 다룹니다.

#### 📜 Code Summary

<details>

  - Start()
    - IsAttack 변수를 false로 초기화하고, maxHp를 hp 값으로 설정합니다.
  
- Update()
  - 매 프레임마다 호출되며, attack_cool_time 변수를 업데이트합니다.
  
- AttackCharacter()
  - 플레이어의 공격 동작을 처리합니다.
  - attack_cool_time이 0보다 크면 공격을 실행하지 않습니다.
  - IsAttack를 true로 설정하고 1초 후에 CompleteAttack 메서드를 호출하여 공격을 완료합니다.
  - attack_cool_time을 3초로 설정하여 쿨다운을 시작합니다.
  
- TakeDamage()
  - 플레이어가 피해를 받았을 때 호출됩니다.
  - 애니메이션 트리거 "Hit"을 활성화하고 체력(hp)을 감소시킵니다.
  - 체력이 0 이하로 내려가면 0으로 설정하고, GameManager의 HitPlayer() 메서드를 호출하여 게임 매니저에게 플레이어가 피해를 받았음을 알립니다.
  
- TakePotion()
  - 플레이어가 포션을 먹었을 때 호출됩니다.
  - 현재 체력(hp)이 최대 체력(maxHp)보다 작으면 체력을 1 증가시킵니다.
  - GameManager의 TakePotion() 메서드를 호출하여 게임 매니저에게 포션을 먹었다는 정보를 전달합니다.

- CompleteAttack()
  - 공격 동작이 완료되었을 때 호출됩니다.
  - IsAttack을 false로 설정하여 플레이어가 더 이상 공격 중이 아님을 나타냅니다.
  
</details>


#### 💻 Code
<details>
<summary>Class Program</summary>

```cs
using UnityEngine;

public class Player : MonoBehaviour, ICharacter
{
    [SerializeField] private int hp;
    [SerializeField] private float speed;
    [SerializeField] Animator anim;
    [SerializeField] Animator atkAnim;

    public int maxHp;
    public int Hp { get { return hp; } }
    public float Speed { get { return speed; } }

    public bool IsAttack { get; private set; }

    float attack_cool_time = 0f;

    private void Start()
    {
        IsAttack = false;
        maxHp = hp;
    }
    private void Update()
    {
        attack_cool_time-= Time.deltaTime;
    }
    public void AttackCharacter()
    {
        if (attack_cool_time > 0f) return;
        IsAttack = true;
        Invoke("CompleteAttack", 1f);
        attack_cool_time = 3f;
    }

    public void TakeDamage()
    {
        anim.SetTrigger("Hit");
        hp -= 1;

        if (hp < 0) { hp = 0; }
        GameManager.Instance.HitPlayer();
    }

   public void TakePotion()
    {
        if(hp < maxHp)
        {
            hp += 1;
        }
        GameManager.Instance.TakePotion();
    }

    public void CompleteAttack()
    {
        IsAttack=false;
    }

}

```
</details>
