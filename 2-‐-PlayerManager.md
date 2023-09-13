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
  
