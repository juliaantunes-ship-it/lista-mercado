<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>🛒 Lista de Compras</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.24.5/babel.min.js"></script>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { height: 100%; background: #f4efe6; }
    body { -webkit-tap-highlight-color: transparent; }
    ::-webkit-scrollbar { display: none; }
    * { scrollbar-width: none; }
    input, button { font-family: inherit; }
  </style>
</head>
<body>
  <div id="root"></div>
  <script type="text/babel">
    const { useState, useRef, useEffect } = React;


const C = {
  bg: "#f4efe6", card: "#fffcf7", text: "#241a0e", muted: "#7a6550",
  border: "#e2d8c8", cafe: "#b5651d", tenda: "#bf2a1e",
  carrefour: "#0052a5", feira: "#2d6a2d", acougue: "#7a1212", plan: "#3d3020",
};

const TABS = [
  { key:"plan",      emoji:"📊", short:"Plano",    color:C.plan      },
  { key:"cafe",      emoji:"☀️", short:"Café",     color:C.cafe      },
  { key:"tenda",     emoji:"🏪", short:"Tenda",    color:C.tenda     },
  { key:"carrefour", emoji:"🛒", short:"Carre.",   color:C.carrefour },
  { key:"feira",     emoji:"🥬", short:"Feira",    color:C.feira     },
  { key:"acougue",   emoji:"🥩", short:"Açougue", color:C.acougue   },
];

const makeId = () => Math.random().toString(36).slice(2, 8);

const INITIAL = {
  plan: {
    label:"📊 Planejamento", color:C.plan,
    note:"2 pessoas · almoço + janta · 30 dias = 60 refeições/mês",
    sections:[
      { id:"ps1", name:"🐔 Frango — 14 refeições", items:[
        { id:"p1", name:"Strogonoff (3 kg)",         qty:"6 refeições", note:"~500g/refeição · rende 2 dias cada" },
        { id:"p2", name:"Passarinho (1,5 kg)",       qty:"3 refeições", note:"~500g/refeição" },
        { id:"p3", name:"Filé de frango (10 un.)",   qty:"5 refeições", note:"2 filés por refeição" },
      ]},
      { id:"ps2", name:"🥩 Boi — 14 refeições", items:[
        { id:"p4", name:"Bife coxão mole (14 un.)",  qty:"7 refeições", note:"2 bifes por refeição" },
        { id:"p5", name:"Músculo em cubos (1,5 kg)", qty:"3 refeições", note:"~500g por refeição" },
        { id:"p6", name:"Carne moída acém (1 kg)",   qty:"4 refeições", note:"~250g por refeição" },
      ]},
      { id:"ps3", name:"🐷 Porco — 2 refeições (mínimo)", items:[
        { id:"p7", name:"Linguiça calabresa (400 g)", qty:"2 refeições", note:"para feijão ou churrasco eventual" },
        { id:"p8", name:"Bacon cubinhos (100 g)",     qty:"só tempero",  note:"não conta refeição" },
      ]},
      { id:"ps4", name:"🥚 Ovos, Peixe e Leguminosas — ~30 refeições", items:[
        { id:"p9",  name:"Ovos (40 un.)",             qty:"8 refeições", note:"mexido, omelete, ovo frito" },
        { id:"p10", name:"Feijão carioca (2 kg)",     qty:"8 refeições", note:"proteína mais barata do cardápio" },
        { id:"p11", name:"Lentilha (500 g)",          qty:"3 refeições", note:"cozinha em 20 min, sem deixar de molho" },
        { id:"p12", name:"Atum + Sardinha (6 latas)", qty:"4 refeições", note:"salada, macarrão, arroz rápido" },
        { id:"p13", name:"Salmão (2× 300 g)",         qty:"2 refeições", note:"1 por quinzena" },
        { id:"p14", name:"Hambúrguer (1 pct)",        qty:"1 refeição",  note:"pra um dia corrido" },
      ]},
    ]
  },
  cafe: {
    label:"☀️ Café & Lanche", color:C.cafe,
    alert:"⚠️ Sempre falta antes de acabar a quinzena — quantidades reforçadas!",
    sections:[
      { id:"cs1", name:"Pão e Laticínios", items:[
        { id:"ca1", name:"Pão de forma integral", qty:"4 pcts/mês",  note:"1 pct por semana" },
        { id:"ca2", name:"Requeijão",             qty:"2 potes",     note:"1 por quinzena" },
        { id:"ca3", name:"Manteiga sem sal",      qty:"1 tablete",   note:"mais saudável que margarina" },
        { id:"ca4", name:"Margarina Qualy",       qty:"1 pote",      note:"reduzir — manteiga substitui" },
        { id:"ca5", name:"Queijo fatiado",        qty:"2 peças",     note:"1 por quinzena" },
        { id:"ca6", name:"Iogurte natural",       qty:"18 potinhos", note:"antes: 12 — aumentado pois faltava!" },
      ]},
      { id:"cs2", name:"Grãos, Sementes e Extras", items:[
        { id:"ca7",  name:"Café",               qty:"2 pcts",     note:"1 por quinzena" },
        { id:"ca8",  name:"Leite",              qty:"8 caixas",   note:"para café, vitamina, iogurte" },
        { id:"ca9",  name:"Mel",               qty:"1 pote",     note:"dura o mês" },
        { id:"ca10", name:"Chia",              qty:"1 pct",      note:"para iogurte, vitaminas" },
        { id:"ca11", name:"Aveia em flocos",   qty:"1 pct 500g", note:"baratíssima, sustenta, versátil" },
        { id:"ca12", name:"Granola sem açúcar",qty:"1 pct",      note:"para iogurte e vitaminas" },
        { id:"ca13", name:"Tapioca (goma)",    qty:"2 pcts",     note:"opção saudável ao pão" },
        { id:"ca14", name:"Castanha mix",      qty:"2 pcts 100g",note:"café e lanche da tarde" },
      ]},
      { id:"cs3", name:"Lanche da Tarde", items:[
        { id:"ca15", name:"Biscoito integral",      qty:"1 pct",       note:"algo de qualidade" },
        { id:"ca16", name:"Frutas",                 qty:"ver aba Feira",note:"banana, maçã — fáceis de lanchar" },
        { id:"ca17", name:"Chocolate meio amargo",  qty:"2 barras",    note:"1 por quinzena 🍫" },
      ]},
    ]
  },
  tenda: {
    label:"🏪 Tenda", color:C.tenda,
    sections:[
      { id:"ts1", name:"Base da Despensa", items:[
        { id:"t1",  name:"Arroz (5 kg)",          qty:"2 sacos/mês",     note:"verificar se está R$16" },
        { id:"t2",  name:"Feijão carioca (1 kg)", qty:"2 pcts",          note:"econômico — proteína do dia a dia" },
        { id:"t3",  name:"Lentilha (500 g)",      qty:"1 pct",           note:"cozinha rápido, muito nutritiva" },
        { id:"t4",  name:"Macarrão espaguete",    qty:"3 pcts",          note:"mês completo" },
        { id:"t5",  name:"Molho de tomate Fugini",qty:"6 pcts",          note:"mês completo (máx 2 por compra)" },
        { id:"t6",  name:"Sal",                   qty:"1 pct",           note:"repor quando acabar" },
        { id:"t7",  name:"Açúcar",                qty:"1 pct",           note:"reduzir — mel e frutas substituem" },
        { id:"t8",  name:"Óleo",                  qty:"1 (se precisar)", note:"" },
        { id:"t9",  name:"Milho em lata",         qty:"5 latas",         note:"mês completo" },
        { id:"t10", name:"Atum em lata",          qty:"4 latas",         note:"proteína rápida" },
        { id:"t11", name:"Sardinha",              qty:"2 latas",         note:"econômica e nutritiva" },
        { id:"t12", name:"Creme de leite",        qty:"6 latas/cx",      note:"mês completo" },
        { id:"t13", name:"Leite condensado",      qty:"2 latas",         note:"para doces eventuais" },
      ]},
      { id:"ts2", name:"Temperos e Condimentos", items:[
        { id:"t14", name:"Azeite extra virgem",   qty:"1 frasco",        note:"usar no dia a dia" },
        { id:"t15", name:"Shoyu",                 qty:"1 (se precisar)", note:"" },
        { id:"t16", name:"Molho inglês",          qty:"1 (se precisar)", note:"" },
        { id:"t17", name:"Ketchup / Mostarda",    qty:"1 de cada",       note:"se precisar" },
        { id:"t18", name:"Azeitona",              qty:"1 pote",          note:"" },
        { id:"t19", name:"Champignon",            qty:"2 latas",         note:"strogonoff, massas" },
        { id:"t20", name:"Páprica defumada",      qty:"1 (se precisar)", note:"" },
        { id:"t21", name:"Farofa pronta",         qty:"1 pct",           note:"" },
        { id:"t22", name:"Papel alumínio",        qty:"1 rolo",          note:"" },
      ]},
      { id:"ts3", name:"Snacks e Bebidas", items:[
        { id:"t23", name:"Cerveja Juju",          qty:"comparar app",    note:"checar os dois mercados" },
        { id:"t24", name:"Cerveja Eisenbahn",     qty:"ver quantidade",  note:"" },
        { id:"t25", name:"Suco de laranja",       qty:"1 (eventual)",    note:"" },
        { id:"t26", name:"Milho pipoca",          qty:"1 pct",           note:"lanche barato e saudável!" },
      ]},
      { id:"ts4", name:"Limpeza e Higiene", items:[
        { id:"t27", name:"Detergente",            qty:"2 unid.",         note:"mês completo" },
        { id:"t28", name:"Esponja de louça",      qty:"1 pct",           note:"" },
        { id:"t29", name:"Sabonete Palmolive",    qty:"3 unid.",         note:"mês completo" },
        { id:"t30", name:"Sabonete líquido",      qty:"1 (se precisar)", note:"" },
        { id:"t31", name:"Lenço umedecido",       qty:"1 pct",           note:"" },
      ]},
      { id:"ts5", name:"Eventual (repor quando acabar)", items:[
        { id:"t32", name:"Sabão de lavar roupa",  qty:"1 pct/cx",        note:"" },
        { id:"t33", name:"Amaciante",             qty:"1 frasco",        note:"" },
        { id:"t34", name:"Saco de lixo grande",   qty:"1 rolo",          note:"" },
        { id:"t35", name:"Shampoo + condicionador",qty:"1 de cada",      note:"" },
        { id:"t36", name:"Pé de galinha",         qty:"se tiver! 👀",    note:"" },
      ]},
    ]
  },
  carrefour: {
    label:"🛒 Carrefour", color:C.carrefour,
    note:"💙 Preferir aqui para acumular cashback nos itens maiores",
    sections:[
      { id:"crs1", name:"Proteínas e Frios", items:[
        { id:"cr1", name:"Ovos",                    qty:"40 unid./mês",  note:"comprar os 40 de uma vez" },
        { id:"cr2", name:"Salmão fresco",           qty:"300g/quinzena", note:"" },
        { id:"cr3", name:"Hambúrguer artesanal",    qty:"1 pct",         note:"refeição fácil" },
        { id:"cr4", name:"Pão de hambúrguer",       qty:"1 pct",         note:"" },
        { id:"cr5", name:"Requeijão",               qty:"2 potes",       note:"1 por quinzena" },
        { id:"cr6", name:"Queijo ralado Carrefour", qty:"1 pct",         note:"" },
      ]},
      { id:"crs2", name:"Mercearia Saudável", items:[
        { id:"cr7",  name:"Azeite extra virgem",    qty:"1 frasco",      note:"se não tiver na Tenda" },
        { id:"cr8",  name:"Castanha mix",           qty:"2 pcts 100g",   note:"" },
        { id:"cr9",  name:"Chia",                   qty:"1 pct",         note:"" },
        { id:"cr10", name:"Aveia em flocos",        qty:"1 pct",         note:"" },
        { id:"cr11", name:"Batata palha",           qty:"1 pct",         note:"" },
      ]},
      { id:"crs3", name:"Limpeza e Higiene (cashback)", items:[
        { id:"cr12", name:"Papel toalha",           qty:"1 pct",         note:"" },
        { id:"cr13", name:"Desodorante Secret",     qty:"1",             note:"lavanda" },
        { id:"cr14", name:"Shampoo + condicionador",qty:"1 de cada",     note:"se precisar repor" },
      ]},
      { id:"crs4", name:"Bebidas", items:[
        { id:"cr15", name:"Cerveja Juju",           qty:"comparar Tenda",note:"cashback conta aqui" },
      ]},
    ]
  },
  feira: {
    label:"🥬 Feira / Hortifruti", color:C.feira,
    note:"🌿 Priorizar a feira — mais barato, mais fresco",
    sections:[
      { id:"fs1", name:"Legumes e Raízes", items:[
        { id:"f1", name:"Batata",               qty:"10 unid./mês",       note:"5 por quinzena" },
        { id:"f2", name:"Cebola",               qty:"5 unid.",            note:"base de quase tudo" },
        { id:"f3", name:"Alho",                 qty:"5 cabeças",          note:"" },
        { id:"f4", name:"Cenoura",              qty:"500g",               note:"barata, versátil, nutritiva" },
        { id:"f5", name:"Abobrinha ou chuchu",  qty:"2~3 unid.",          note:"legume barato para o dia a dia" },
        { id:"f6", name:"Tomate",               qty:"1 kg",               note:"salada e molho fresco" },
        { id:"f7", name:"Limão",                qty:"10 unid.",           note:"5 por quinzena" },
        { id:"f8", name:"Pimentão",             qty:"2 unid.",            note:"para carnes e refogados" },
      ]},
      { id:"fs2", name:"Verduras para Salada", items:[
        { id:"f9",  name:"Alface",              qty:"2 pés",              note:"1 por quinzena" },
        { id:"f10", name:"Rúcula ou agrião",    qty:"1 maço",             note:"varia a salada" },
        { id:"f11", name:"Pepino",              qty:"2 unid.",            note:"" },
        { id:"f12", name:"Outros legumes",      qty:"a gosto",            note:"o que estiver bonito e barato" },
      ]},
      { id:"fs3", name:"Frutas (pelo menos 4 diferentes)", items:[
        { id:"f13", name:"Banana",              qty:"2 pencas",           note:"café da manhã e lanche" },
        { id:"f14", name:"Mamão",               qty:"1 unid.",            note:"digestivo, barato" },
        { id:"f15", name:"Maçã ou pera",        qty:"6 unid.",            note:"fácil de lanchar" },
        { id:"f16", name:"Melão, melancia ou uva",qty:"1 unid./pct",     note:"variar conforme época" },
        { id:"f17", name:"4ª fruta da semana",  qty:"o que estiver barato",note:"" },
      ]},
    ]
  },
  acougue: {
    label:"🥩 Açougue — 1 mês completo", color:C.acougue,
    note:"🧮 Calculado para 2 pessoas · 2 refeições/dia · ~60 refeições/mês",
    sections:[
      { id:"as1", name:"🐔 Frango — 14 refeições", items:[
        { id:"a1", name:"Frango p/ strogonoff", qty:"3 kg",     note:"~500g/refeição → 6 refeições" },
        { id:"a2", name:"Frango à passarinho",  qty:"1,5 kg",   note:"~500g/refeição → 3 refeições" },
        { id:"a3", name:"Filé de frango",       qty:"10 unid.", note:"2 filés por refeição → 5 refeições" },
      ]},
      { id:"as2", name:"🥩 Boi — 14 refeições", items:[
        { id:"a4", name:"Bife coxão mole",      qty:"14 bifes", note:"2 bifes por refeição → 7 refeições" },
        { id:"a5", name:"Músculo em cubos",     qty:"1,5 kg",   note:"~500g/refeição → 3 refeições" },
        { id:"a6", name:"Carne moída acém",     qty:"1 kg",     note:"~250g/refeição → 4 refeições" },
      ]},
      { id:"as3", name:"🐷 Porco — 2 refeições (mínimo)", items:[
        { id:"a7", name:"Linguiça calabresa",   qty:"400 g",    note:"para feijão ou churrasco eventual" },
        { id:"a8", name:"Bacon em cubinhos",    qty:"100 g",    note:"só para tempero" },
      ]},
      { id:"as4", name:"🥚 Outros (completam ~30 refeições)", items:[
        { id:"a9",  name:"Ovos (Carrefour)",        qty:"40 unid.", note:"~8 refeições" },
        { id:"a10", name:"Feijão carioca (Tenda)",  qty:"2 kg",     note:"~8 refeições" },
        { id:"a11", name:"Lentilha (Tenda)",        qty:"500 g",    note:"~3 refeições" },
        { id:"a12", name:"Atum + sardinha (Tenda)", qty:"6 latas",  note:"~4 refeições" },
        { id:"a13", name:"Salmão (Carrefour)",      qty:"2× 300g",  note:"~2 refeições" },
        { id:"a14", name:"Hambúrguer (Carrefour)",  qty:"1 pct",    note:"~1 refeição" },
      ]},
    ]
  },
};

function buildChecked(data) {
  const s = {};
  Object.values(data).forEach(store =>
    store.sections.forEach(sec =>
      sec.items.forEach(item => { s[item.id] = false; })
    )
  );
  return s;
}

function getProgress(sk, data, checked) {
  if (sk === "plan") return null;
  const all = data[sk].sections.flatMap(s => s.items);
  const done = all.filter(i => checked[i.id]).length;
  return { done, total: all.length };
}

// ── Inline item editor ──────────────────────────────────────────────────
function ItemEditor({ item, color, onSave, onCancel }) {
  const [name, setName] = useState(item.name);
  const [qty,  setQty]  = useState(item.qty  || "");
  const [note, setNote] = useState(item.note || "");
  const ref = useRef();
  useEffect(() => { ref.current?.focus(); }, []);

  const inp = {
    width:"100%", boxSizing:"border-box",
    border:`1px solid ${C.border}`, borderRadius:6,
    padding:"7px 9px", fontSize:14, fontFamily:"inherit",
    background:"#fffcf7", color:C.text, outline:"none",
    marginBottom:7, display:"block",
  };
  return (
    <div style={{ padding:"10px 12px", background:"#fffef5",
      border:`1.5px solid ${color}55`, borderRadius:10, margin:"4px 0" }}>
      <div style={{ fontSize:10, letterSpacing:2, color, textTransform:"uppercase",
        marginBottom:8, fontWeight:"bold" }}>editar item</div>
      <input ref={ref} value={name} onChange={e=>setName(e.target.value)}
        placeholder="Nome do item *" style={inp}/>
      <input value={qty} onChange={e=>setQty(e.target.value)}
        placeholder="Quantidade (ex: 2 pcts)" style={inp}/>
      <input value={note} onChange={e=>setNote(e.target.value)}
        placeholder="Observação (opcional)" style={{...inp, marginBottom:10}}/>
      <div style={{ display:"flex", gap:8 }}>
        <button onClick={()=>onSave({...item,name,qty,note})} style={{
          flex:1, background:color, color:"#fff", border:"none", borderRadius:7,
          padding:"8px", fontSize:13, cursor:"pointer", fontFamily:"inherit", fontWeight:"bold",
        }}>✓ Salvar</button>
        <button onClick={onCancel} style={{
          flex:1, background:"#eee", color:C.muted, border:"none", borderRadius:7,
          padding:"8px", fontSize:13, cursor:"pointer", fontFamily:"inherit",
        }}>Cancelar</button>
      </div>
    </div>
  );
}

// ── Inline section name editor ──────────────────────────────────────────
function SectionEditor({ value, color, onSave, onCancel }) {
  const [v, setV] = useState(value);
  const ref = useRef();
  useEffect(() => { ref.current?.focus(); }, []);
  return (
    <div style={{ display:"flex", gap:6, padding:"8px 12px",
      alignItems:"center", background:C.bg, borderBottom:`1px solid ${C.border}` }}>
      <input ref={ref} value={v} onChange={e=>setV(e.target.value)} style={{
        flex:1, border:`1.5px solid ${color}`, borderRadius:6,
        padding:"6px 9px", fontSize:12, fontFamily:"inherit",
        background:"#fffcf7", color:C.text, outline:"none",
        fontWeight:"bold", letterSpacing:1,
      }}/>
      <button onClick={()=>onSave(v)} style={{
        background:color, color:"#fff", border:"none", borderRadius:6,
        padding:"6px 12px", fontSize:13, cursor:"pointer" }}>✓</button>
      <button onClick={onCancel} style={{
        background:"#ddd", color:C.muted, border:"none", borderRadius:6,
        padding:"6px 12px", fontSize:13, cursor:"pointer" }}>✕</button>
    </div>
  );
}

// ── Main App ────────────────────────────────────────────────────────────
function App() {
  const [data,    setData]    = useState(INITIAL);
  const [checked, setChecked] = useState(() => buildChecked(INITIAL));
  const [active,  setActive]  = useState("plan");
  const [editMode, setEditMode] = useState(false);
  const [loaded,   setLoaded]  = useState(false); // true after storage load

  // edit state
  const [editingItem,    setEditingItem]    = useState(null);
  const [editingSection, setEditingSection] = useState(null);
  const [addingInSec,    setAddingInSec]    = useState(null);
  const [addingSec,      setAddingSec]      = useState(null);
  const [showReset,      setShowReset]      = useState(false);

  // ── load from localStorage on mount ──
  useEffect(() => {
    try {
      const savedData    = localStorage.getItem("lista-data");
      const savedChecked = localStorage.getItem("lista-checked");
      if (savedData)    setData(JSON.parse(savedData));
      if (savedChecked) setChecked(JSON.parse(savedChecked));
    } catch (_) {}
    setLoaded(true);
  }, []);

  // ── persist to storage whenever data or checked changes (after load) ──
  useEffect(() => {
    if (!loaded) return;
    try { localStorage.setItem("lista-data", JSON.stringify(data)); } catch(_) {}
  }, [data, loaded]);

  useEffect(() => {
    if (!loaded) return;
    try { localStorage.setItem("lista-checked", JSON.stringify(checked)); } catch(_) {}
  }, [checked, loaded]);

  const clearEditing = () => {
    setEditingItem(null); setEditingSection(null);
    setAddingInSec(null); setAddingSec(null);
  };
  const toggle = id => { if (!editMode) setChecked(p=>({...p,[id]:!p[id]})); };

  // ── data mutations ──
  const saveItem = (sk, secId, updated) => {
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: d[sk].sections.map(s =>
      s.id !== secId ? s : { ...s, items: s.items.map(it => it.id === updated.id ? updated : it) }
    )}}));
    setEditingItem(null);
  };
  const deleteItem = (sk, secId, itemId) => {
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: d[sk].sections.map(s =>
      s.id !== secId ? s : { ...s, items: s.items.filter(it => it.id !== itemId) }
    )}}));
    setChecked(p => { const n={...p}; delete n[itemId]; return n; });
  };
  const addItem = (sk, secId, ni) => {
    const id = makeId();
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: d[sk].sections.map(s =>
      s.id !== secId ? s : { ...s, items: [...s.items, {...ni, id}] }
    )}}));
    setChecked(p => ({...p, [id]: false}));
    setAddingInSec(null);
  };
  const renameSection = (sk, secId, name) => {
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: d[sk].sections.map(s =>
      s.id !== secId ? s : { ...s, name }
    )}}));
    setEditingSection(null);
  };
  const deleteSection = (sk, secId) => {
    const sec = data[sk].sections.find(s => s.id === secId);
    const ids = sec?.items.map(i => i.id) || [];
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: d[sk].sections.filter(s => s.id !== secId) }}));
    setChecked(p => { const n={...p}; ids.forEach(id => delete n[id]); return n; });
  };
  const addSection = (sk, name) => {
    const id = makeId();
    setData(d => ({ ...d, [sk]: { ...d[sk], sections: [...d[sk].sections, {id, name, items:[]}] }}));
    setAddingSec(null);
  };
  const resetAll = () => {
    const fresh = buildChecked(data);
    setChecked(fresh);
    setShowReset(false);
    try { localStorage.setItem("lista-checked", JSON.stringify(fresh)); } catch(_) {}
  };

  if (!loaded) return (
    <div style={{ display:"flex", alignItems:"center", justifyContent:"center",
      minHeight:"100vh", background:C.bg, flexDirection:"column", gap:12 }}>
      <div style={{ fontSize:28 }}>🛒</div>
      <div style={{ fontSize:14, color:C.muted, fontFamily:"Georgia,serif" }}>Carregando lista…</div>
    </div>
  );

  // ── totals ──
  const totalItems = Object.keys(checked).length;
  const totalDone  = Object.values(checked).filter(Boolean).length;
  const globalPct  = totalItems ? Math.round((totalDone/totalItems)*100) : 0;

  // ── render sections (shared by plan + store tabs) ──
  const renderSections = (sk) => {
    const store = data[sk];
    return store.sections.map(sec => (
      <div key={sec.id}>
        {/* section header */}
        {editMode && editingSection === sec.id ? (
          <SectionEditor value={sec.name} color={store.color}
            onSave={v => renameSection(sk, sec.id, v)}
            onCancel={() => setEditingSection(null)}/>
        ) : (
          <div style={{ display:"flex", alignItems:"center", gap:8,
            padding: sk==="plan" ? "13px 20px 6px" : "11px 20px 5px",
            background:C.bg, borderBottom:`1px solid ${C.border}` }}>
            <div style={{ flex:1,
              fontSize: sk==="plan" ? 13 : 10,
              fontWeight:"bold",
              letterSpacing: sk==="plan" ? 0.3 : 2.5,
              textTransform: sk==="plan" ? "none" : "uppercase",
              color: store.color }}>
              {sec.name}
            </div>
            {editMode && (
              <div style={{ display:"flex", gap:5 }}>
                <button onClick={() => { clearEditing(); setEditingSection(sec.id); }}
                  style={{ background:"transparent", border:`1px solid ${C.border}`,
                    borderRadius:5, padding:"2px 7px", fontSize:11, cursor:"pointer", color:C.muted }}>✏️</button>
                <button onClick={() => deleteSection(sk, sec.id)}
                  style={{ background:"transparent", border:"1px solid #fcc",
                    borderRadius:5, padding:"2px 7px", fontSize:11, cursor:"pointer", color:"#c0392b" }}>✕ seção</button>
              </div>
            )}
          </div>
        )}

        {/* items */}
        {sec.items.map(item => (
          <div key={item.id}>
            {editMode && editingItem === item.id ? (
              <div style={{ padding:"4px 12px" }}>
                <ItemEditor item={item} color={store.color}
                  onSave={u => saveItem(sk, sec.id, u)}
                  onCancel={() => setEditingItem(null)}/>
              </div>
            ) : (
              <div onClick={() => toggle(item.id)} style={{
                display:"flex", alignItems:"flex-start", gap:12,
                padding:"12px 16px 12px 20px",
                borderBottom:`1px solid ${C.border}`,
                background: (!editMode && checked[item.id]) ? "#f0f7f0" : C.card,
                cursor: editMode ? "default" : "pointer",
                userSelect:"none", transition:"background 0.15s",
              }}>
                {!editMode && (
                  <div style={{ width:22, height:22, borderRadius:6, flexShrink:0, marginTop:2,
                    border:`2px solid ${checked[item.id] ? store.color : C.border}`,
                    background: checked[item.id] ? store.color : "transparent",
                    display:"flex", alignItems:"center", justifyContent:"center", transition:"all 0.2s" }}>
                    {checked[item.id] && <span style={{ color:"#fff", fontSize:12, fontWeight:"bold", lineHeight:1 }}>✓</span>}
                  </div>
                )}
                <div style={{ flex:1, minWidth:0 }}>
                  <div style={{ fontSize:15, lineHeight:1.3,
                    color: (!editMode && checked[item.id]) ? "#aaa" : C.text,
                    textDecoration: (!editMode && checked[item.id]) ? "line-through" : "none" }}>
                    {item.name}
                  </div>
                  <div style={{ display:"flex", gap:8, marginTop:3, flexWrap:"wrap", alignItems:"center" }}>
                    {item.qty && (
                      <span style={{ fontSize:11, fontWeight:"bold", borderRadius:4, padding:"1px 6px",
                        color: (!editMode && checked[item.id]) ? "#bbb" : store.color,
                        background: (!editMode && checked[item.id]) ? "#f5f5f5" : store.color+"18" }}>
                        {item.qty}
                      </span>
                    )}
                    {item.note && (
                      <span style={{ fontSize:11, fontStyle:"italic",
                        color: (!editMode && checked[item.id]) ? "#ccc" : C.muted }}>
                        {item.note}
                      </span>
                    )}
                  </div>
                </div>
                {editMode && (
                  <div style={{ display:"flex", gap:5, flexShrink:0, marginTop:2 }}>
                    <button onClick={e => { e.stopPropagation(); clearEditing(); setEditingItem(item.id); }}
                      style={{ background:"transparent", border:`1px solid ${C.border}`,
                        borderRadius:5, padding:"4px 9px", fontSize:13, cursor:"pointer", color:C.muted }}>✏️</button>
                    <button onClick={e => { e.stopPropagation(); deleteItem(sk, sec.id, item.id); }}
                      style={{ background:"transparent", border:"1px solid #fcc",
                        borderRadius:5, padding:"4px 9px", fontSize:13, cursor:"pointer", color:"#c0392b" }}>✕</button>
                  </div>
                )}
              </div>
            )}
          </div>
        ))}

        {/* add item row */}
        {editMode && (
          addingInSec === sec.id ? (
            <div style={{ padding:"4px 12px" }}>
              <ItemEditor item={{ id:"__new__", name:"", qty:"", note:"" }} color={store.color}
                onSave={u => addItem(sk, sec.id, u)}
                onCancel={() => setAddingInSec(null)}/>
            </div>
          ) : (
            <button onClick={() => { clearEditing(); setAddingInSec(sec.id); }} style={{
              display:"block", width:"100%", textAlign:"left",
              padding:"9px 20px", background:"transparent", border:"none",
              borderBottom:`1px solid ${C.border}`,
              fontSize:12, color:store.color, cursor:"pointer", fontFamily:"inherit",
            }}>＋ adicionar item</button>
          )
        )}
      </div>
    ));
  };

  // ── store banner (progress + notes) ──
  const renderBanner = (sk) => {
    const store = data[sk];
    const prog = getProgress(sk, data, checked);
    const pct = prog ? Math.round((prog.done/prog.total)*100) : 0;
    return (
      <div style={{ background:store.color, color:"#fff", padding:"16px 20px 14px" }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start" }}>
          <div style={{ fontSize:19, fontWeight:"bold" }}>{store.label}</div>
          {prog && <div style={{ textAlign:"right" }}>
            <div style={{ fontSize:21, fontWeight:"bold" }}>{pct}%</div>
            <div style={{ fontSize:11, opacity:.7 }}>{prog.done}/{prog.total}</div>
          </div>}
        </div>
        {prog && (
          <div style={{ marginTop:10, background:"rgba(255,255,255,0.2)", borderRadius:4, height:4 }}>
            <div style={{ background:"#fff", borderRadius:4, height:4, width:`${pct}%`, transition:"width 0.3s" }}/>
          </div>
        )}
        {store.alert && (
          <div style={{ marginTop:10, background:"rgba(255,255,255,0.18)", borderRadius:8, padding:"8px 12px", fontSize:12 }}>
            {store.alert}
          </div>
        )}
        {store.note && (
          <div style={{ marginTop:8, background:"rgba(255,255,255,0.12)", borderRadius:8, padding:"7px 12px", fontSize:12, opacity:.9 }}>
            {store.note}
          </div>
        )}
      </div>
    );
  };

  return (
    <div style={{ fontFamily:"'Palatino Linotype','Book Antiqua',Palatino,Georgia,serif",
      background:C.bg, minHeight:"100vh", maxWidth:480, margin:"0 auto" }}>

      {/* ── STICKY HEADER ── */}
      <div style={{ background:"#1e160b", padding:"16px 16px 0",
        position:"sticky", top:0, zIndex:20, boxShadow:"0 3px 16px rgba(0,0,0,0.28)" }}>

        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:10 }}>
          <div>
            <div style={{ fontSize:10, letterSpacing:3, color:"#7a6040", textTransform:"uppercase" }}>lista mensal</div>
            <div style={{ fontSize:18, fontWeight:"bold", color:"#f4efe6", letterSpacing:-0.3, marginTop:2 }}>
              Compras & Refeições
            </div>
          </div>
          <div style={{ display:"flex", alignItems:"center", gap:7 }}>
            {/* edit toggle */}
            <button onClick={() => { setEditMode(p=>!p); clearEditing(); }} style={{
              background: editMode ? "#c8a830" : "#2e200f",
              color: editMode ? "#1e160b" : "#9a8060",
              border:"none", borderRadius:8, padding:"6px 11px",
              fontSize:12, cursor:"pointer", fontWeight: editMode?"bold":"normal",
              fontFamily:"inherit", transition:"all 0.2s",
            }}>{editMode ? "✏️ Editando" : "✏️ Editar"}</button>
            {/* progress */}
            <div style={{ textAlign:"right" }}>
              <div style={{ fontSize:17, fontWeight:"bold", color:"#f4efe6" }}>{globalPct}%</div>
              <div style={{ fontSize:10, color:"#7a6040" }}>{totalDone}/{totalItems}</div>
            </div>
            {/* reset */}
            <button onClick={() => setShowReset(p=>!p)}
              style={{ background:"#2e200f", border:"none", color:"#7a6040",
                borderRadius:8, padding:"6px 9px", fontSize:15, cursor:"pointer" }}>↺</button>
          </div>
        </div>

        {showReset && (
          <div style={{ background:"#2e200f", borderRadius:8, padding:"9px 12px",
            marginBottom:10, display:"flex", gap:8, alignItems:"center" }}>
            <span style={{ fontSize:12, color:"#c4a47c", flex:1 }}>Zerar toda a lista?</span>
            <button onClick={resetAll} style={{ background:C.tenda, color:"#fff", border:"none",
              borderRadius:6, padding:"5px 12px", fontSize:12, cursor:"pointer" }}>Sim</button>
            <button onClick={() => setShowReset(false)} style={{ background:"#444", color:"#fff",
              border:"none", borderRadius:6, padding:"5px 12px", fontSize:12, cursor:"pointer" }}>Não</button>
          </div>
        )}

        {editMode && (
          <div style={{ background:"#c8a83022", border:"1px solid #c8a83066", borderRadius:8,
            padding:"7px 12px", marginBottom:10, fontSize:12, color:"#c8a830" }}>
            ✏️ Toque em <b>✏️</b> para editar item · <b>✕</b> para apagar · <b>＋ adicionar item</b> para inserir
          </div>
        )}

        {/* TABS */}
        <div style={{ display:"flex", gap:1, overflowX:"auto", scrollbarWidth:"none" }}>
          {TABS.map(tab => {
            const prog = tab.key !== "plan" ? getProgress(tab.key, data, checked) : null;
            const isActive = active === tab.key;
            return (
              <button key={tab.key} onClick={() => { setActive(tab.key); clearEditing(); }} style={{
                background: isActive ? tab.color : "transparent",
                color: isActive ? "#fff" : "#7a6040",
                border:"none", borderRadius:"8px 8px 0 0",
                padding:"7px 11px 9px", fontSize:11, fontFamily:"inherit",
                cursor:"pointer", whiteSpace:"nowrap", flexShrink:0,
                fontWeight: isActive ? "bold" : "normal", transition:"all 0.15s",
                display:"flex", flexDirection:"column", alignItems:"center", gap:2,
              }}>
                <span style={{ fontSize:14 }}>{tab.emoji}</span>
                <span>{tab.short}</span>
                {prog && <span style={{ fontSize:9, opacity: isActive?0.8:0.5 }}>{prog.done}/{prog.total}</span>}
              </button>
            );
          })}
        </div>
      </div>

      {/* ── CONTENT ── */}
      <div style={{ paddingBottom:48 }}>

        {/* PLAN tab */}
        {active === "plan" && (
          <div>
            <div style={{ background:C.plan, color:"#f4efe6", padding:"18px 20px 16px" }}>
              <div style={{ fontSize:11, letterSpacing:3, opacity:.6, textTransform:"uppercase", marginBottom:4 }}>meta mensal</div>
              <div style={{ fontSize:26, fontWeight:"bold", letterSpacing:-1 }}>60 refeições</div>
              <div style={{ fontSize:12, opacity:.7, marginTop:3 }}>{data.plan.note}</div>
              <div style={{ display:"flex", gap:10, marginTop:14 }}>
                {[["28","refeições c/ carne"],["~30","ovos, peixe, legumes"],["60","total coberto"]].map(([n,l],i)=>(
                  <div key={i} style={{ background:"rgba(255,255,255,0.1)", borderRadius:10, padding:"9px 12px", flex:1 }}>
                    <div style={{ fontSize:19, fontWeight:"bold" }}>{n}</div>
                    <div style={{ fontSize:10, opacity:.7, marginTop:2 }}>{l}</div>
                  </div>
                ))}
              </div>
            </div>
            {renderSections("plan")}
            {editMode && (
              addingSec === "plan" ? (
                <div style={{ padding:"8px 12px" }}>
                  <SectionEditor value="" color={C.plan}
                    onSave={name => addSection("plan", name)}
                    onCancel={() => setAddingSec(null)}/>
                </div>
              ) : (
                <button onClick={() => { clearEditing(); setAddingSec("plan"); }} style={{
                  display:"block", width:"100%", textAlign:"center", padding:"14px",
                  background:"transparent", border:`2px dashed ${C.plan}44`,
                  fontSize:13, color:C.plan, cursor:"pointer", fontFamily:"inherit", marginTop:4,
                }}>＋ nova seção</button>
              )
            )}
          </div>
        )}

        {/* STORE tabs */}
        {active !== "plan" && (
          <div>
            {renderBanner(active)}
            {renderSections(active)}
            {editMode && (
              addingSec === active ? (
                <div style={{ padding:"8px 12px" }}>
                  <SectionEditor value="" color={data[active].color}
                    onSave={name => addSection(active, name)}
                    onCancel={() => setAddingSec(null)}/>
                </div>
              ) : (
                <button onClick={() => { clearEditing(); setAddingSec(active); }} style={{
                  display:"block", width:"100%", textAlign:"center", padding:"14px",
                  background:"transparent", border:`2px dashed ${data[active].color}44`,
                  fontSize:13, color:data[active].color, cursor:"pointer", fontFamily:"inherit", marginTop:4,
                }}>＋ nova seção</button>
              )
            )}
          </div>
        )}
      </div>
    </div>
  );
}


    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<App />);
  </script>
</body>
</html>
