
```c#
public class LevelManager : MonoBehaviour {

    public void LoadLevel(string levelName)
    {
        print("Following level will be loaded: " + levelName);
        SceneManager.LoadScene(levelName);
    }

    public void BrickDestroyed()
    {
        if (HitPlatformController.PlatformCounter <= 0)
            LoadNextLevel();
    }

    public void QuitGame()
    {
        Application.Quit();
    }

    private void LoadNextLevel()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
    }
}
```