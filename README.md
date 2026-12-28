# Voxel Frontier · 方块猎人

A first-person browser game built with Three.js. Defend a fort against waves of enemies and place blocks to reshape the battlefield between shots.

## Run locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000) in a desktop browser and click **点击开始游戏**. The page loads Three.js r128 from a CDN, so the first load needs internet access.

## Controls

| Action | Input |
| --- | --- |
| Move and jump | WASD and Space |
| Look and fire | Mouse and left click |
| Place a block | Right click |
| Choose grass, dirt, stone or wood | 1–4 |
| Reload | R |

## Explore the code

[The single HTML file](index.html) contains the interface, rendering and gameplay. Start with `terrainHeight` and `getGroundY` to see how terrain height is calculated, then follow `placeBlock` and `removeBlockAt` to see how the world changes during play.

<details>
<summary>中文说明</summary>

在仓库目录运行上面的命令，用电脑浏览器打开本地页面。按 1–4 切换材料，右键搭建掩体，同时抵挡一波波敌人。

</details>
