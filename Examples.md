# Example 1

![Cloud example](assets/example1.png)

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

# Example 2

![Cloud example](assets/example2.png)

```bash
bin/clouder cloud:from-url https://en.wikipedia.org/wiki/Tag_cloud \
    --width=800 \
    --height=200 \
    --font=Airmole_Antique.ttf \
    --vertical-probability=25 \
    --placer=linear-h \
    --background-color=#ffffff \
    --min-font-size=10 \
    --max-font-size=100 \
    --font-size-boost=dim \
    --sort-by=count \
    --sort-order=desc \
    --palette="Beautyful Blues"
    --precise
```

# Example 3

![Cloud example](assets/example3.png)

```bash
bin/clouder cloud:from-url https://en.wikipedia.org/wiki/Tag_cloud \
    --width=500 \
    --height=300 \
    --font=TheThreeStoogesFont.ttf \
    --vertical-probability=75 \
    --placer=spirangle \
    --background-color=#ABCDEF \
    --min-font-size=8 \
    --max-font-size=30 \
    --font-size-boost=dim \
    --sort-by=angle \
    --sort-order=desc \
    --palette="Facebook"
```
