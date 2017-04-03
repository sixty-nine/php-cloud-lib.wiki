# Example 1

```bash
bin/clouder cloud:from-url https://en.wikipedia.org/wiki/Tag_cloud \
    --width=800 \
    --height=600 \
    --font=Airmole_Antique.ttf \
    --vertical-probability=25 \
    --placer=circular \
    --background-color=#000000 \
    --min-font-size=8 \
    --max-font-size=56 \
    --font-size-boost=dim \
    --sort-by=count \
    --sort-order=desc \
    --palette="Metro UI"
```

![Cloud example](assets/example1.png)
