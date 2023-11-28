# Feature Branches
All of the following feature branches have been done by either lordraindance2 or poetahto. Credit the both of us if you found our work to be useful!
```bash
git remote add miwo https://github.com/magical-ice-winged-otter/pokeemerald-expansion.git
git pull miwo <feature branch>
```

## Dynamic Move Visual Fix: `dynamic-moves`
Some moves in gen 3 do not update based on certain calculations, such as hidden power having different typing based on IVs, or judgement having different typing based on held plate. This branch fixes that, and also makes it easier to add new dynamic moves. All of the files are in `battle_dynamic.{c, h}`

![Imgur 1](https://i.imgur.com/21Kp4ox.png) ![Imgur 2](https://i.imgur.com/YvvSkl9.png)