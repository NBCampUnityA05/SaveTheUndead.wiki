# 📌 UIManager
**🎇 Managed by 문현우**

- 게임의 UI를 관리하는 기능을 담당합니다. 

## 📜 Code Summary

<details>

  - Awake() 
    - instance 필드가 null이면, 이 클래스의 인스턴스를 생성하고, gameObject를 씬에서 제거되지 않도록 설정합니다.
  
  - LoadScene(string sceneName)
    - 지정된 이름의 씬을 로드하는 메서드입니다.
  
  - SetGameObjectActive(GameObject gameObject, bool active)
    -  지정된 GameObject의 활성화 여부를 설정하는 메서드입니다.
  
</details>


## 💻 Code
<details>
<summary>UIManager</summary>

```cs
using UnityEngine;
using UnityEngine.SceneManagement;

public class UIManager : MonoBehaviour
{
    public static UIManager instance;

    void Awake()
    {
        if (instance == null)
        {
            instance = this;
            DontDestroyOnLoad(gameObject);
        }
    }

    public void LoadScene(string sceneName)
    {
        SceneManager.LoadScene(sceneName);
    }

    public void SetGameObjectActive(GameObject gameObject, bool active)
    {
        gameObject.SetActive(active);
    }


}

```
</details>