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

<style>
.markdown-body details.book {width:min(320px,100%);margin:20px auto}
.book section{overflow:hidden;border:1px solid white;border-radius:20px;background:linear-gradient(135deg,#f9fcffdd,#e3f2ffbb,#f3efffaa);box-shadow:0 8px 24px #294d7817,0 0 0 1px #477bad24;backdrop-filter:blur(16px);font:300 16px/1.6 "Microsoft YaHei Light",sans-serif;color:#263e55}
#messages{max-height:280px;overflow:auto;padding:16px;overscroll-behavior:contain}
.book article{overflow-wrap:anywhere;white-space:pre-wrap}
.book article+article{border-top:1px solid #41628022;margin-top:12px;padding-top:12px}
.book header{display:flex;justify-content:space-between;gap:8px;color:#315f8a;font-weight:500}
.book time,.book output,#older{font-size:13px;color:#496581}
.book form{background:#ffffff91;border-top:1px solid #41628022;padding:12px 16px;display:grid;gap:8px}
.book input,.book textarea{width:100%;box-sizing:border-box;background:transparent;border:0;font:inherit;color:inherit;padding:4px}
.book textarea{resize:vertical;min-height:62px;border-top:1px solid #41628018}
.book footer{display:flex;align-items:center;justify-content:space-between;gap:8px}
.book button{border:0;border-radius:12px;background:#2467a8;color:white;padding:7px 16px;cursor:pointer;font:inherit;flex:none}
.book button:disabled{opacity:.55}
.book .action{background:transparent;color:#245e99;font-size:14px;padding:4px 0;margin-right:12px}
.book .action:hover{text-decoration:underline}
.book .branch{margin:6px 0 0 14px;padding-left:12px;border-left:2px solid #99bee480;font-size:15px}
.book .branch .text{text-indent:1em}
.book .branch header{flex-wrap:wrap}
.book article{white-space:normal;overflow-wrap:anywhere}
.book .text{white-space:pre-wrap}
.book .replying{color:#365b78;font-size:14px;overflow-wrap:anywhere}
.book [hidden]{display:none!important}
#older{background:transparent;width:100%}
</style>

<details class="bio book">
<summary>留言板</summary>
<section aria-label="公开留言板">
<div id="messages" tabindex="0"><button id="older" hidden>查看更早留言</button><div id="entries"></div></div>
<form id="guestform">
<input name="nickname" maxlength="20" placeholder="昵称（选填）" aria-label="昵称（选填）" />
<textarea name="body" required maxlength="500" placeholder="留下你想说的话……" aria-label="留言内容"></textarea>
<footer><output aria-live="polite">留言将公开显示</output><button type="submit">发送</button></footer>
</form>
</section>
</details>

<script>
(() => {
const endpoint='https://qowmquvogxqdnwyvzaed.supabase.co', key='sb_publishable_Xs52otJyMVfTd1RxBJBaRw_dmxPaOZ7';
const book=document.querySelector('.book'), form=book.querySelector('form'), status=form.querySelector('output'), list=book.querySelector('#entries'), pane=book.querySelector('#messages'), older=book.querySelector('#older'), send=form.querySelector('button');
let rows=[], busy=false;
async function rpc(name,data){
 const res=await fetch(endpoint+'/rest/v1/rpc/'+name,{method:'POST',headers:{apikey:key,'Content-Type':'application/json'},body:JSON.stringify(data),signal:AbortSignal.timeout(12000)});
 if(!res.ok)throw Error();
 return res.json();
}
let target=null;
const el=t=>document.createElement(t);
function action(label,fn){
 const b=el('button');b.type='button';b.className='action';b.textContent=label;b.onclick=fn;return b;
}
const banner=el('div');banner.className='replying';banner.hidden=true;form.prepend(banner);
function choose(root,row){
 if(busy)return;
 target=root?{root,row}:null;
 banner.hidden=!root;
 send.textContent=root?'发送回复':'发送';
 if(root){
 banner.replaceChildren('回复 '+row.nickname+'　',action('取消',()=>choose(null)));
 form.elements.body.focus();
 }
}
function entry(root,row){
 const item=el('article'), head=el('header'), time=el('time'), text=el('div');
 time.textContent=new Date(row.created_at).toLocaleString('zh-CN',{month:'numeric',day:'numeric',hour:'2-digit',minute:'2-digit'});
 head.append(row.nickname,time);
 text.className='text';text.textContent=(row.recipient?'回复 '+row.recipient+'：':'')+row.body;
 item.append(head,text,action('回复',()=>choose(root,row)));
 return item;
}
async function expand(root,more=false){
 if(root.loading)return;
 root.loading=true;
 try{
 const page=await rpc('reply_list',{thread:root.id,before_id:more?root.children[0].id:null});
 root.more=page.length>20;
 root.children=page.slice(0,20).reverse().concat(more?root.children:[]);
 root.open=true;
 if(!root.more)root.total=root.children.length;
 render();
 }catch{status.textContent='回复加载失败，请重试'}
 finally{root.loading=false}
}
function render(){
 const y=pane.scrollTop;
 list.replaceChildren();
 if(!rows.length)list.textContent='还没有留言，来写第一条吧。';
 for(const row of rows){
 const item=entry(row,row);
 if(row.total){
 const toggle=action(row.open?'收起回复':'查看 '+row.total+' 条回复',()=>{
 if(row.open){row.open=false;render()}else expand(row);
 });
 toggle.setAttribute('aria-expanded',String(!!row.open));item.append(toggle);
 if(row.open){
 const branch=el('div');branch.className='branch';
 if(row.more)branch.append(action('更早的回复',()=>expand(row,true)));
 for(const reply of row.children)branch.append(entry(row,reply));
 if(row.children.length>3)branch.append(action('收起回复',()=>{row.open=false;render();list.children[rows.indexOf(row)]?.scrollIntoView({block:'nearest'})}));
 item.append(branch);
 }
 }
 list.append(item);
 }
 pane.scrollTop=y;
}
async function read(more=false){
 if(busy)return;
 busy=send.disabled=older.disabled=true;
 try{
 const height=pane.scrollHeight;
 const page=await rpc('thread_list',{before_id:more?rows[0].id:null});
 older.hidden=page.length<=20;
 rows=page.slice(0,20).reverse().concat(more?rows:[]);
 render();pane.scrollTop=more?pane.scrollHeight-height:pane.scrollHeight;
 status.textContent='留言将公开显示';
 }catch{status.textContent='读取失败，请收起后重试'}
 finally{busy=send.disabled=older.disabled=false}
}
book.ontoggle=()=>{if(book.open&&!target)read()};
older.onclick=()=>read(true);
form.onsubmit=async e=>{
 e.preventDefault();
 const body=form.elements.body.value.trim(), nickname=form.elements.nickname.value.trim();
 if(busy)return;
 if(!body){status.textContent='请输入留言';return}
 busy=send.disabled=true;
 form.elements.body.readOnly=true;
 try{
 if(target){
 const {root,row}=target;
 await rpc('reply_post',{thread:root.id,target:row===root?null:row.id,author:nickname,msg:body});
 root.total=(root.total||0)+1;
 form.elements.body.value='';
 target=null;banner.hidden=true;send.textContent='发送';
 status.textContent='回复已公开发布';
 render();await expand(root);
 const parent=list.children[rows.indexOf(root)];
 parent?.querySelector('.branch article:last-of-type')?.scrollIntoView({block:'nearest'});
 return;
 }
 const [row]=await rpc('guest_post',{msg:body,author:nickname});
 rows.push(row);render();pane.scrollTop=pane.scrollHeight;form.elements.body.value='';status.textContent='留言已公开发布';
 }catch{status.textContent='未确认发送结果，请稍后刷新查看'}
 finally{busy=send.disabled=form.elements.body.readOnly=false}
};
})();
</script>
