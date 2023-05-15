### Content
A project that expands and then reduces the size by utilizing UGUI images to create a pop-up system

### Script
- Utilizes the raw image's uv mapping to set the value on the x-axis to continuously increase each frame to create an infinite background scrolling 
  effect.

``` 
public class Parallax : MonoBehaviour
{
    [SerializeField] Rect rect;
    [SerializeField] RawImage rawImage;

    [SerializeField] float speed = 0.25f;

    void Update()
    {
        rect = rawImage.uvRect;
        rect.x += Time.deltaTime * speed;

        rawImage.uvRect = rect;
    }
}
```