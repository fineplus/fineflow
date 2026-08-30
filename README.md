

<!-- PROJECT LOGO -->


<div align="center">
  <a href="https://github.com/fineplus/fineflow">
    <img src="https://fineplus.github.io/fineflow-home/logo.png" alt="Logo" width="180" height="180">
  </a>
<h1 align="center" >FineFlow</h1>
<div align="center" >everything can be workflow</div>
<a href="https://fineplus.github.io/fineflow-home/"><strong>docs</strong></a>
<a>|</a>
<a href="https://github.com/fineplus/fineflow/releases/tag/fineflow"><strong>download</strong></a>
<a>|</a>
<a href="https://www.bilibili.com/video/BV1Nx4y1Y7HH"><strong>video</strong></a>


</div>

# 1. Introduction


<div style="display: flex;flex-direction: column;gap:0.5rem;align-items: center">
    <div style="flex:1 1;width: 70%">
        <h2 align="center" >Nodes and flows</h2>
        <img src="https://fineplus.github.io/fineflow-home/demo2.png">
    </div>
    <div style="flex:1 1;width: 70%">
        <h2 align="center" >Design your nodes</h2>
        <img src="https://fineplus.github.io/fineflow-home/node-design/node-design/node_edit_des.png">
    </div>
</div>



# 2. Development

1. clone
```shell
git clone https://github.com/fineplus/fineflow.git
```

2. dev
```shell
cd fineflow

pnpm install

# VITE_API_BASE_URL defaults to http://127.0.0.1:8021
pnpm tauri dev
```

3. build
```shell
pnpm tauri build
```
