# 📌 BulletManager
**🎇 Managed by 김광수**

- Bullet을 관리하는 기능을 담당합니다. 

## 📜 Code Summary

<details>

  - Awake() 
    - 인스턴스 변수를 BulletManager 개체로 초기화합니다.
  
- ShotBullet():
  - 지정된 유형과 속도로 탄환을 발사하는 메서드입니다. 
  - Prefabs 배열에서 지정된 spawnPos위치와 지정된 Quaternion회전으로 게임오브젝트를 인스턴스화합니다. 
  - 탄환의 속도를 지정된 속도로 설정합니다. 
  
</details>

## 💻 Code
<details>
<summary>BulletManager.cs</summary>

```cs
using UnityEngine;

public enum BulletType
{
    Enemy,
    Player,
    Potion,
    Bomb,
}

public class BulletManager : MonoBehaviour
{
    public static BulletManager Instance { get; private set; }

    [SerializeField] private GameObject[] prefabs = new GameObject[4];

    public Camera mainCamera;

    private void Awake()
    {
        if (Instance == null) Instance = this;
    }

    public void ShotBullet(BulletType type, Vector3 spawnPos, float speed)
    {
        GameObject bullet = Instantiate(prefabs[(int)type], spawnPos, Quaternion.identity);
        bullet.GetComponent<Bullet>().speed = speed;
    }
}


```
</details>

--- 

# ✔️ Bomb
**🎇 Managed by 김광수**

- Bomb, 폭탄을 관리하는 기능을 담당합니다. Bullet 클래스를 상속하고 있습니다. 

## 📜 Code Summary

<details>

  - OnTriggerEnter2D()
    - 폭탄이 다른 Collider2D 객체와 충돌할 때 호출됩니다. 
    - 폭탄이 아직 맞지 않았다면, 충돌하는 객체가 Player인지 확인합니다.
    - 만약 player라면, Player가 공격중(왼쪽 마우스)인지 확인합니다.
    - Player가 공격 중이라면, HitBomb()메서드를 호출합니다. 
    - 공격 중이지 않으면, BurstBomb() 메서드를 호출합니다.
  
  - HitBomb()
    - isHit 플래그를 ture로 설정하고, 폭탄의 속도를 증가시키며, 폭탄의 방향을 무작위로 회전시킵니다.
  
  - BurstBomb()
    - AttackCharacter() 메서드를 호출하여 폭탄의 폭발 범위 내에 있는 캐릭터를 공격합니다.
    - 폭탄의 현재 위치에 폭발 애니메이션을 배치합니다. 
  
</details>

## 💻 Code
<details>
<summary>Bomb.cs</summary>

```cs
using UnityEngine;

public class Bomb : Bullet
{
    [SerializeField] private GameObject burstPrefabs;
    bool isHit = false;
    public void OnTriggerEnter2D(Collider2D collision)
    {
        if (!isHit)
        {
            Player player = collision.GetComponentInParent<Player>();
            if (player != null)
            {
                if (player.IsAttack)
                {
                    HitBomb();
                }
                else
                {
                    BurstBomb();
                }
            }
        }
        else
        {
            Enemy enemy = collision.GetComponentInParent<Enemy>();
            if (enemy != null)
            {
                BurstBomb();
            }
        }
        
    }

    public void BurstBomb()
    {
        AttackCharacter();
        Instantiate(burstPrefabs,transform.position, Quaternion.identity);
        
    }

    public void HitBomb()
    {
        isHit = true;
        float rotZ = Random.Range(-20f, 20f);
        moveDirection = Quaternion.AngleAxis(rotZ, Vector3.up) * moveDirection * -1;
        speed += 1f;
    }
}


```
</details>