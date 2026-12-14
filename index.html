const fm = FileManager.local();
const path = fm.joinPath(
  fm.documentsDirectory(),
  "dual-counter-data.json"
);

let data = {
  counts:[0,0],
  names:["人員 A","人員 B"],
  history:[]
};

if(fm.fileExists(path)){
  try{
    data=JSON.parse(fm.readString(path));
  }catch(e){
    throw new Error("無法讀取原有紀錄，請勿覆蓋資料。");
  }
}

const initial=JSON.stringify(data)
  .replace(/</g,"\\u003c");

const w=new WebView();

await w.loadHTML(`
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<style>
*{
  box-sizing:border-box;
  touch-action:manipulation;
  -webkit-tap-highlight-color:transparent;
}
body{
  margin:0;
  padding:16px 12px;
  background:#f5f3ec;
  color:#26382f;
  font-family:-apple-system,sans-serif;
  text-align:center;
}
h2{font-size:22px}
#total{
  font-size:64px;
  font-weight:800;
}
.label{
  font-size:13px;
  color:#888;
  margin-top:12px;
}
.panels{
  display:grid;
  grid-template-columns:minmax(0,1fr) minmax(0,1fr);
  gap:10px;
  margin-top:18px;
}
.panel{
  background:white;
  padding:12px 9px;
  border-radius:18px;
  min-width:0;
}
.left{
  --accent:#237b52;
  --light:#edf5ef;
}
.right{
  --accent:#356b9a;
  --light:#edf2f8;
}
.name{
  width:100%;
  border:0;
  border-radius:10px;
  background:var(--light);
  color:var(--accent);
  text-align:center;
  font-size:17px;
  padding:12px 4px;
  font-weight:600;
}
.count{
  font-size:60px;
  font-weight:800;
  color:var(--accent);
  font-variant-numeric:tabular-nums;
}
.marks{
  height:110px;
  overflow-y:auto;
  touch-action:pan-y;
  background:var(--light);
  border-radius:12px;
  padding:8px;
  margin-top:12px;
  display:flex;
  flex-wrap:wrap;
  align-content:flex-start;
  gap:5px;
}
.status{
  font-size:12px;
  color:#777;
  margin:10px 0;
}
button{
  border:0;
  border-radius:12px;
  font-family:inherit;
  touch-action:manipulation;
  -webkit-user-select:none;
  user-select:none;
}
.add{
  width:100%;
  height:180px;
  background:var(--accent);
  color:white;
  font-size:18px;
  font-weight:600;
}
.add:active{filter:brightness(.8)}
.plus{
  display:block;
  font-size:48px;
}
.undo{
  width:100%;
  margin-top:10px;
  padding:14px 0;
  background:var(--light);
  color:var(--accent);
  font-size:15px;
}
.reset{
  width:100%;
  padding:14px 0 4px;
  background:transparent;
  color:#888;
}
.wide{
  width:100%;
  margin-top:12px;
  padding:15px;
  background:transparent;
  border:1px solid #ccc;
  color:#555;
  font-size:15px;
}
#saved{
  font-size:12px;
  color:#888;
  margin:14px 0;
}
.overlay{
  display:none;
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.45);
  align-items:center;
  justify-content:center;
  z-index:999;
}
.dialog{
  width:88%;
  max-width:400px;
  background:white;
  padding:22px;
  border-radius:20px;
}
.dialog button{
  padding:14px 20px;
  font-size:16px;
}
.confirm{
  background:#b94343;
  color:white;
}
#historyList{
  max-height:55vh;
  overflow:auto;
  text-align:left;
}
.record{
  background:#f5f3ec;
  border-radius:12px;
  padding:12px;
  margin-bottom:10px;
  font-size:15px;
  line-height:1.8;
}
.date{
  color:#888;
  font-size:12px;
}
</style>
</head>

<body>
<h2>雙人加工盤數紀錄</h2>
<div class="label">合計完成盤數</div>
<div id="total">0</div>
<div>盤</div>

<div class="panels" id="panels"></div>

<button class="wide" onclick="openReset(2)">
↻ 兩人同時歸零
</button>

<button class="wide" onclick="showHistory()">
▤ 歷史加工紀錄
</button>

<div id="saved">讀取紀錄中</div>

<div class="overlay" id="modal">
  <div class="dialog">
    <h3>確定重新計數？</h3>
    <p id="resetText"></p>
    <p style="font-size:13px;color:#888">
    原有盤數將保留於歷史紀錄
    </p>
    <button onclick="closeReset()">取消</button>
    <button class="confirm" onclick="doReset()">
    儲存並歸零
    </button>
  </div>
</div>

<div class="overlay" id="historyModal">
  <div class="dialog">
    <h3>歷史加工紀錄</h3>
    <div id="historyList"></div>
    <button class="wide" onclick="closeHistory()">
    關閉
    </button>
  </div>
</div>

<script>

let data=${initial};
let resetTarget=-1;
let version=0;
let acknowledged=0;

const colors=["#237b52","#356b9a"];

const strokes=[
  [8,7,36,7],
  [22,7,22,36],
  [22,20,35,20],
  [10,17,10,36],
  [5,36,39,36]
];

for(let i=0;i<2;i++){

  document.getElementById("panels").innerHTML+=
  '<div class="panel '+(i===0?"left":"right")+'">'+
  '<input class="name" id="name'+i+'" maxlength="12" oninput="rename('+i+',this.value)">'+
  '<div class="label">目前已完成</div>'+
  '<div class="count" id="count'+i+'">0</div>'+
  '<div>盤</div>'+
  '<div class="marks" id="marks'+i+'"></div>'+
  '<div class="status" id="status'+i+'"></div>'+
  '<button class="add" onclick="change('+i+',1)">'+
  '<span class="plus">＋1</span>完成一盤</button>'+
  '<button class="undo" onclick="change('+i+',-1)">↶ 撤銷一筆</button>'+
  '<button class="reset" onclick="openReset('+i+')">重新計數</button>'+
  '</div>';
}

for(let i=0;i<2;i++){
  document.getElementById("name"+i).value=
    data.names[i];
}

function save(){
  version++;
  document.getElementById("saved").textContent=
    "儲存中…";
}

function rename(i,value){
  data.names[i]=value;
  save();
}

function render(){

  document.getElementById("total").textContent=
    data.counts[0]+data.counts[1];

  for(let i=0;i<2;i++){

    let n=data.counts[i];

    document.getElementById("count"+i).textContent=n;

    let h="";

    for(let j=0;j<Math.ceil(n/5);j++){

      h+='<svg width="29" height="29" viewBox="0 0 44 44">';

      for(let k=0;k<Math.min(5,n-j*5);k++){

        let s=strokes[k];

        h+='<line x1="'+s[0]+
        '" y1="'+s[1]+
        '" x2="'+s[2]+
        '" y2="'+s[3]+
        '" stroke="'+colors[i]+
        '" stroke-width="3.5" stroke-linecap="round"/>';
      }

      h+='</svg>';
    }

    let marks=document.getElementById("marks"+i);

    marks.innerHTML=h;
    marks.scrollTop=marks.scrollHeight;

    document.getElementById("status"+i).textContent=
      Math.floor(n/5)+" 正字・"+n%5+" 筆";
  }
}

function change(i,v){
  data.counts[i]=Math.max(0,data.counts[i]+v);
  save();
  render();
}

function openReset(i){

  resetTarget=i;

  document.getElementById("resetText").textContent=
    i===2
    ?"確定清除兩人的目前盤數？"
    :"確定清除 "+data.names[i]+" 的目前盤數？";

  document.getElementById("modal").style.display="flex";
}

function closeReset(){
  document.getElementById("modal").style.display="none";
  resetTarget=-1;
}

function doReset(){

  let ids=resetTarget===2?[0,1]:[resetTarget];

  let items=ids.filter(function(i){
    return i>=0 && data.counts[i]>0;
  }).map(function(i){
    return {
      name:data.names[i],
      count:data.counts[i]
    };
  });

  if(items.length){
    data.history.unshift({
      date:new Date().toISOString(),
      items:items
    });
  }

  ids.forEach(function(i){
    if(i>=0)data.counts[i]=0;
  });

  save();
  render();
  closeReset();
}

function showHistory(){

  const list=document.getElementById("historyList");
  list.innerHTML="";

  if(!data.history.length){
    list.textContent="目前尚無歷史紀錄";
  }

  data.history.forEach(function(r){

    const box=document.createElement("div");
    box.className="record";

    const date=document.createElement("div");
    date.className="date";
    date.textContent=new Date(r.date)
      .toLocaleString("zh-TW");

    box.appendChild(date);

    let total=0;

    r.items.forEach(function(item){

      const line=document.createElement("div");
      line.textContent=item.name+"："+item.count+" 盤";
      box.appendChild(line);
      total+=item.count;
    });

    const sum=document.createElement("strong");
    sum.textContent="合計："+total+" 盤";
    box.appendChild(sum);

    list.appendChild(box);
  });

  document.getElementById("historyModal")
    .style.display="flex";
}

function closeHistory(){
  document.getElementById("historyModal")
    .style.display="none";
}

document.addEventListener("dblclick",function(e){
  e.preventDefault();
},{passive:false});

["gesturestart","gesturechange","gestureend"]
.forEach(function(event){
  document.addEventListener(event,function(e){
    e.preventDefault();
  },{passive:false});
});

render();
save();

</script>
</body>
</html>
`);

let closed=false;

async function persist(){

  const result=await w.evaluateJavaScript(
    "JSON.stringify({version:version,data:data})"
  );

  const snapshot=JSON.parse(result);

  fm.writeString(
    path,
    JSON.stringify(snapshot.data)
  );

  await w.evaluateJavaScript(
    "acknowledged="+snapshot.version+
    ";if(version===acknowledged){"+
    "document.getElementById('saved').textContent="+
    "'✓ 紀錄已儲存於手機本機';}"
  );
}

async function monitor(){

  let last=-1;

  while(!closed){

    try{

      const current=await w.evaluateJavaScript("version");

      if(current!==last){
        await persist();
        last=current;
      }

    }catch(e){

      if(!closed){
        try{
          await w.evaluateJavaScript(
            "document.getElementById('saved').textContent='儲存失敗，請勿關閉頁面';"
          );
        }catch(ignore){}
      }
    }

    await new Promise(resolve=>{
      Timer.schedule(0.1,false,resolve);
    });
  }
}

const task=monitor();

try{
  await w.present(true);
}finally{
  closed=true;
  await task;
  try{
    await persist();
  }catch(e){}
}

Script.complete();
