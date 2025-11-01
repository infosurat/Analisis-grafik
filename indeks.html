<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Pattern Matcher</title>
<style>
 body { font-family: sans-serif; margin: 20px; }
 h1 { font-size: 20px; margin-bottom: 10px; }
 .result-box { margin-top: 20px; padding: 15px; border: 1px solid #ccc; border-radius: 6px; }
 img { max-width: 100%; margin-top: 10px; }
</style>
</head>
<body>
<h1>Analisis Pola</h1>
<input type="file" id="testImage" accept="image/*" />
<button id="runBtn">Cocokkan Pola</button>
<div id="output" class="result-box"></div><script>
function getModels(){ return JSON.parse(localStorage.getItem('modelPatterns')||'[]'); }

function averageHash(img){
 const size=16;
 const canvas=document.createElement('canvas');
 canvas.width=canvas.height=size;
 const ctx=canvas.getContext('2d');
 ctx.drawImage(img,0,0,size,size);
 const data=ctx.getImageData(0,0,size,size).data;
 let gray=[];
 for(let i=0;i<data.length;i+=4){ gray.push((data[i]+data[i+1]+data[i+2])/3); }
 const avg=gray.reduce((a,b)=>a+b)/gray.length;
 return gray.map(v=>v>avg?1:0).join('');
}

function hamming(a,b){ let c=0; for(let i=0;i<a.length;i++) if(a[i]!=b[i]) c++; return c; }

document.getElementById('runBtn').onclick=()=>{
 const file=document.getElementById('testImage').files[0];
 if(!file) return alert('Upload gambar dulu');
 const img=new Image();
 img.onload=()=>{
   const testHash=averageHash(img);
   let best=null;
   getModels().forEach(m=>{
     const ref=new Image();
     ref.onload=()=>{
       const refHash=averageHash(ref);
       const dist=hamming(testHash,refHash);
       const score=Math.round((1-dist/256)*100);
       if(!best||score>best.score) best={model:m.note,src:m.img,score};
       document.getElementById('output').innerHTML=`<b>Model Terdekat:</b><br>${best.model}<br>Kemiripan: ${best.score}%<br><img src="${best.src}" />`;
     };
     ref.src=m.img;
   });
 };
 img.src=URL.createObjectURL(file);
};
</script></body>
</html>
