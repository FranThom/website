---
layout: default
title: 作业如何运行
nav_order: 1
permalink: /run/
translated_from: 003c147557e6e91d15e4598052ecfc9a0fdffc20
---

# 作业如何运行
{: .no_toc }

从启动的表单到运行时环境镜像的容器
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：AnsibleForms 的作业在哪里运行，以及本节中把作业送到那里的三个部分。

---

## 从表单到容器

启动的表单成为一个作业，作业从控制器到它运行的 playbook 要经过三步：

1. **控制器**：它检查表单、保存作业，并把作业交给一个运行器，即表单指定的运行器或其类型的默认运行器
2. **运行器**：用于 playbook 和工作流的 AnsibleForms 自带运行器，或 AWX、AAP、Ascender、Jenkins、Rundeck 或 Semaphore
3. **容器**：AnsibleForms 的运行器为作业启动一个使用某个运行时环境镜像的容器，作业结束时删除

控制器本身不运行任何 playbook。已弃用的 Node 运行器则在它自己的容器中运行每个 playbook，其镜像此时就是运行时环境；其他产品的运行器则按该产品的方式运行其模板和作业。

---

## 在 AnsibleForms 运行器上

在 AnsibleForms 运行器 (即 Go 编写的 Runner) 上，一个 playbook 作业按以下步骤运行，编号与图中一致：

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 510" role="img" aria-labelledby="afg-title afg-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afg-title">作业如何在 AnsibleForms 运行器上运行</title>
<desc id="afg-desc">浏览器、控制器、AnsibleForms 运行器、作业容器、镜像仓库和受管主机，以及图下列表中的步骤 1 到 8。</desc>
<style>
.afg-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afg-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afg-solid{fill:var(--body-background-color)}
.afg-back{stroke-opacity:.45}
.afg-zone{fill:none;stroke:currentColor;stroke-opacity:.5;stroke-width:1.3;stroke-dasharray:7 5}
.afg-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afg-proc{fill:var(--af-accent-soft);stroke:var(--link-color);stroke-opacity:.6;stroke-width:1}
.afg-opt{stroke-dasharray:5 4}
.afg-t{fill:currentColor;font-size:13px;font-weight:600}
.afg-p{fill:currentColor;font-size:12px;font-weight:600}
.afg-s{fill:var(--af-muted);font-size:11px}
.afg-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afg-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afg-ws{stroke:var(--link-color);stroke-width:2;fill:none}
.afg-n{fill:var(--link-color)}
.afg-nt{fill:var(--body-background-color);font-size:11px;font-weight:700}
</style>
<defs>
<marker id="afg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afg-zone" x="165" y="20" width="420" height="390" rx="14"/>
<text class="afg-h" x="181" y="44">容器主机或 Kubernetes 集群</text>
<text class="afg-s" x="181" y="61">由您运行；出站运行器可以位于另一个网络</text>
<rect class="afg-box" x="12" y="106" width="118" height="64" rx="10"/>
<text class="afg-t" x="71" y="133" text-anchor="middle">浏览器</text>
<text class="afg-s" x="71" y="151" text-anchor="middle">表单、作业页面</text>
<rect class="afg-main" x="190" y="90" width="140" height="262" rx="12"/>
<text class="afg-h" x="260" y="114" text-anchor="middle">控制器</text>
<text class="afg-s" x="260" y="131" text-anchor="middle">Web 应用、API、worker</text>
<rect class="afg-inner" x="202" y="138" width="116" height="40" rx="8"/>
<text class="afg-t" x="260" y="155" text-anchor="middle">运行器</text>
<text class="afg-s" x="260" y="170" text-anchor="middle">密封密钥</text>
<rect class="afg-inner" x="202" y="186" width="116" height="44" rx="8"/>
<text class="afg-t" x="260" y="205" text-anchor="middle">运行器中枢</text>
<text class="afg-s" x="260" y="221" text-anchor="middle">保存后确认</text>
<rect class="afg-main afg-solid" x="390" y="90" width="180" height="130" rx="12"/>
<text class="afg-h" x="480" y="114" text-anchor="middle">AnsibleForms 运行器</text>
<text class="afg-s" x="480" y="131" text-anchor="middle">一个 Go 二进制，uid 1000</text>
<text class="afg-s" x="480" y="146" text-anchor="middle">Docker、Podman 或 Kubernetes</text>
<rect class="afg-inner" x="402" y="164" width="156" height="42" rx="8"/>
<text class="afg-t" x="480" y="182" text-anchor="middle">Spool</text>
<text class="afg-s" x="480" y="197" text-anchor="middle">保留至确认</text>
<text class="afg-p" x="360" y="252" text-anchor="middle">一个</text>
<text class="afg-p" x="360" y="267" text-anchor="middle">Web-</text>
<text class="afg-p" x="360" y="282" text-anchor="middle">Socket</text>
<rect class="afg-main afg-solid afg-back" x="406" y="248" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid afg-back" x="398" y="256" width="164" height="144" rx="12"/>
<rect class="afg-main afg-solid" x="390" y="264" width="164" height="136" rx="12"/>
<text class="afg-h" x="472" y="287" text-anchor="middle">作业容器</text>
<text class="afg-s" x="472" y="303" text-anchor="middle">或 Pod，每个作业一个</text>
<rect class="afg-proc" x="402" y="313" width="140" height="28" rx="6"/>
<text class="afg-p" x="472" y="331" text-anchor="middle">ansible-playbook</text>
<text class="afg-s" x="472" y="358" text-anchor="middle">Python、ansible-core、</text>
<text class="afg-s" x="472" y="372" text-anchor="middle">集合</text>
<text class="afg-s" x="472" y="389" text-anchor="middle">作业结束时删除</text>
<rect class="afg-box" x="600" y="236" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="261" text-anchor="middle">镜像仓库</text>
<text class="afg-s" x="676" y="279" text-anchor="middle">运行时环境</text>
<rect class="afg-box" x="600" y="326" width="152" height="60" rx="10"/>
<text class="afg-t" x="676" y="351" text-anchor="middle">受管主机</text>
<text class="afg-s" x="676" y="369" text-anchor="middle">ssh, WinRM, APIs</text>
<rect class="afg-box" x="190" y="440" width="140" height="60" rx="10"/>
<text class="afg-t" x="260" y="465" text-anchor="middle">MySQL / MariaDB</text>
<text class="afg-s" x="260" y="483" text-anchor="middle">仅供控制器使用</text>
<line class="afg-line" x1="130" y1="124" x2="188" y2="124" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="188" y1="152" x2="132" y2="152" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="330" y1="158" x2="388" y2="158" marker-end="url(#afg-arrow)"/>
<line class="afg-ws" x1="388" y1="208" x2="332" y2="208" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="440" y1="220" x2="440" y2="262" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="520" y1="262" x2="520" y2="222" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="598" y1="282" x2="572" y2="282" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="572" y1="356" x2="598" y2="356" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="225" y1="352" x2="225" y2="438" marker-end="url(#afg-arrow)"/>
<line class="afg-line" x1="295" y1="352" x2="295" y2="438" marker-end="url(#afg-arrow)"/>
<circle class="afg-n" cx="148" cy="124" r="9"/><text class="afg-nt" x="148" y="128" text-anchor="middle">1</text>
<circle class="afg-n" cx="225" cy="405" r="9"/><text class="afg-nt" x="225" y="409" text-anchor="middle">2</text>
<circle class="afg-n" cx="359" cy="158" r="9"/><text class="afg-nt" x="359" y="162" text-anchor="middle">3</text>
<circle class="afg-n" cx="586" cy="268" r="9"/><text class="afg-nt" x="586" y="272" text-anchor="middle">4</text>
<circle class="afg-n" cx="440" cy="241" r="9"/><text class="afg-nt" x="440" y="245" text-anchor="middle">5</text>
<circle class="afg-n" cx="586" cy="342" r="9"/><text class="afg-nt" x="586" y="346" text-anchor="middle">6</text>
<circle class="afg-n" cx="520" cy="241" r="9"/><text class="afg-nt" x="520" y="245" text-anchor="middle">7</text>
<circle class="afg-n" cx="359" cy="208" r="9"/><text class="afg-nt" x="359" y="212" text-anchor="middle">7</text>
<circle class="afg-n" cx="295" cy="405" r="9"/><text class="afg-nt" x="295" y="409" text-anchor="middle">7</text>
<circle class="afg-n" cx="148" cy="152" r="9"/><text class="afg-nt" x="148" y="156" text-anchor="middle">8</text>
</svg>
</div>

1. **启动** : 浏览器启动一个表单，控制器检查表单及其值并保存作业
2. **选择与封装** : 控制器选取表单指定的运行器，否则选其类型的默认运行器，并为它封装作业的密钥
3. **交付** : 持有该运行器套接字的控制器节点将作业连同其文件和封装的密钥发送给它
4. **拉取** : 作业的镜像 (一个运行时环境) 使用其镜像仓库的登录信息从该仓库拉取
5. **开始** : 运行器用该镜像启动一个新容器 (在 Kubernetes 上为 Pod)，并将作业写入其 stdin
6. **运行** : 在该容器中 ansible-core 运行 playbook，通过 ssh、WinRM 或其 API 连接受管主机
7. **输出** : 运行器从容器日志读取作业的各行，保存在其 spool 中并通过套接字发送；控制器每行只保存一次并确认
8. **跟踪** : 浏览器通过控制器跟踪作业，作业结束后容器即被删除

运行器从不连接数据库，控制器也从不与容器引擎通信：参见 [AnsibleForms 运行器](../rte/runner/)。

---

## 本节内容

本节的每一组介绍其中一个部分：

| 组 | 内容 |
|---|---|
| [运行器](../runners.html) | 运行器的类型、添加运行器和批准请求加入的运行器，以及运行器的设置 |
| [AnsibleForms 运行器](../rte/runner/) | AnsibleForms 自带的运行器：其模式和设置，在 Docker、Podman 或 Kubernetes 上，以及多个运行器 |
| [运行时环境](../runtime-environments.html) | 作业的镜像包含什么、在设计器中定义运行时环境、构建器、镜像仓库 |
