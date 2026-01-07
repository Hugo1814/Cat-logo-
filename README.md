<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Catálogo Digital</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f4f4f4; margin:0; padding:20px; }
    h1 { text-align:center; }
    .form, .catalogo { max-width:900px; margin:20px auto; background:#fff; padding:20px; border-radius:8px; }
    input, button { padding:8px; margin:5px 0; width:100%; }
    button { background:#2ecc71; border:none; color:#fff; cursor:pointer; }
    button:hover { opacity:0.9; }
    .produtos { display:grid; grid-template-columns: repeat(auto-fit, minmax(200px,1fr)); gap:15px; }
    .produto { border:1px solid #ddd; border-radius:8px; padding:10px; }
    .produto img { width:100%; height:150px; object-fit:cover; border-radius:6px; }
    .acoes button { background:#3498db; margin-top:5px; }
    .acoes .vender { background:#e67e22; }
    .acoes .excluir { background:#e74c3c; }
  </style>
</head>
<body><h1>📦 Catálogo Digital</h1><div class="form">
  <h2>Adicionar Produto</h2>
  <input type="text" id="nome" placeholder="Nome do produto" />
  <input type="number" id="preco" placeholder="Preço (R$)" />
  <input type="text" id="imagem" placeholder="URL da imagem do produto" />
  <button onclick="adicionarProduto()">Adicionar</button>
</div><div class="catalogo">
  <h2>Produtos</h2>
  <div class="produtos" id="listaProdutos"></div>
</div><script>
  let produtos = JSON.parse(localStorage.getItem('produtos')) || [];

  function salvar() {
    localStorage.setItem('produtos', JSON.stringify(produtos));
    renderizar();
  }

  function adicionarProduto() {
    const nome = document.getElementById('nome').value;
    const preco = document.getElementById('preco').value;
    const imagem = document.getElementById('imagem').value;

    if (!nome || !preco) return alert('Preencha nome e preço');

    produtos.push({ nome, preco, imagem, vendidos: 0, solicitados: 0 });
    salvar();

    document.getElementById('nome').value = '';
    document.getElementById('preco').value = '';
    document.getElementById('imagem').value = '';
  }

  function vender(index) {
    produtos[index].vendidos++;
    salvar();
  }

  function solicitar(index) {
    produtos[index].solicitados++;
    salvar();
  }

  function excluir(index) {
    if (confirm('Excluir produto?')) {
      produtos.splice(index,1);
      salvar();
    }
  }

  function renderizar() {
    const lista = document.getElementById('listaProdutos');
    lista.innerHTML = '';

    produtos.forEach((p, i) => {
      lista.innerHTML += `
        <div class="produto">
          <img src="${p.imagem || 'https://via.placeholder.com/300'}" />
          <h3>${p.nome}</h3>
          <p>💰 R$ ${p.preco}</p>
          <p>✅ Vendidos: ${p.vendidos}</p>
          <p>📥 Solicitados: ${p.solicitados}</p>
         
