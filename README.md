<style>
.markdown-body > h1:first-of-type > a {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  vertical-align: middle;
}
.markdown-body > h1:first-of-type > a::before {
  content: "";
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: url("https://avatars.githubusercontent.com/u/328942938?v=4&s=112") center / cover;
}
.markdown-body dl.profile {
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 10px 8px;
  width: min(320px, 100%);
  align-content: start;
  padding: 20px;
  margin: 0;
  border-radius: 20px;
  border: 1px solid rgba(255,255,255,.9);
  background:
    linear-gradient(128deg, #ffffffd9, #ffffff38 48%, #ffffff80),
    radial-gradient(ellipse at 95% 10%, #b8ddff99, transparent 68%),
    radial-gradient(ellipse at 10% 100%, #dcd5ff80, transparent 66%),
    #edf6ff66;
  -webkit-backdrop-filter: blur(18px) saturate(145%);
  backdrop-filter: blur(18px) saturate(145%);
  box-shadow: 0 10px 28px #294d7814, 0 0 0 1px #477bad20, inset 0 2px 4px #fff;
  box-sizing: border-box;
  font: 300 20px/1.6 "Microsoft YaHei Light", "微软雅黑 Light", "Microsoft YaHei", "PingFang SC", sans-serif;
}
.markdown-body dl.profile > dt,
.markdown-body dl.profile > dd {
  margin: 0;
  padding: 0;
  font: inherit;
}
.markdown-body details.bio {
  width: min(320px, 100%);
  margin: 20px auto;
}
.markdown-body details.bio > summary {
  display: flex;
  align-items: center;
  gap: 10px;
  width: fit-content;
  min-height: 44px;
  margin: 0 auto 14px;
  padding: 0 22px;
  background: linear-gradient(115deg, #f2f8ffac, #d7ebff99 70%, #e9e5ff88);
  border: 1px solid #ffffffdc;
  box-shadow: 0 0 0 1px #477bad24, 0 5px 16px #294d7814, inset 0 1px 3px #fff;
  -webkit-backdrop-filter: blur(16px) saturate(145%);
  backdrop-filter: blur(16px) saturate(145%);
  font: 300 20px/1.5 "Microsoft YaHei Light", "Microsoft YaHei", "PingFang SC", sans-serif;
  list-style: none;
  cursor: pointer;
  border-radius: 12px;
  color: #42688d;
}
.bio > summary::-webkit-details-marker { display: none; }
.bio > summary::before {
  content: "";
  border-block: 7px solid transparent;
  border-left: 11px solid currentColor;
  transition: transform .18s ease;
}
.bio[open] > summary::before { transform: rotate(90deg); }
.markdown-body details.bio > summary:hover { color: #0066cc; background-color: #dcefff99; }
.bio > summary:focus-visible { outline: 2px solid #0969da; }
.markdown-body dl.profile dd button {
  display: block;
  padding: 0;
  border: 0;
  background: transparent;
  color: #0366d6;
  font: inherit;
  cursor: pointer;
  text-align: left;
  overflow-wrap: anywhere;
  user-select: text;
}
#copy-email:hover { text-decoration: underline; }
#copy-status { display: block; font-size: 14px; color: #365b78; }
</style>

<details class="bio">
<summary aria-label="个人信息" title="展开或收起个人信息">个人信息</summary>
<dl class="profile" lang="zh-CN">
  <dt>名称：</dt><dd>lushu</dd>
  <dt>性别：</dt><dd>male</dd>
  <dt>位置：</dt><dd>深圳市南山区</dd>
  <dt>邮箱：</dt><dd><button type="button" id="copy-email" title="点击复制邮箱地址" aria-label="复制邮箱地址 biolushu@163.com">biolushu@163.com</button><span id="copy-status" role="status"></span></dd>
</dl>
</details>

<script>
(() => {
  const button = document.getElementById('copy-email');
  const status = document.getElementById('copy-status');
  let timer;
  button.addEventListener('click', async () => {
    clearTimeout(timer);
    try {
      await navigator.clipboard.writeText(button.textContent.trim());
    } catch {
      const selection = window.getSelection();
      selection.selectAllChildren(button);
      let copied = false;
      try { copied = document.execCommand('copy'); } catch {}
      if (!copied) {
        status.textContent = '请手动复制选中的邮箱地址';
        return;
      }
      selection.removeAllRanges();
    }
    status.textContent = '已复制';
    timer = setTimeout(() => { status.textContent = ''; }, 1800);
  });
})();
</script>
