<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora Shopee Pro | Jhennifer Bicalho</title>
<meta name="description" content="Calculadora profissional para vendedores Shopee. Calcule preço ideal, lucro, ROAS e taxas reais. Criado por Jhennifer Bicalho.">
<meta name="author" content="Jhennifer Bicalho">
<meta name="keywords" content="calculadora shopee, preço venda, lucro, ROAS, taxas shopee, vendedor shopee">

<!-- Open Graph (para compartilhar no WhatsApp, Instagram, etc) -->
<meta property="og:title" content="Calculadora Shopee Pro | Jhennifer Bicalho">
<meta property="og:description" content="Calcule preço ideal, lucro e ROAS com taxas reais da Shopee. Ferramenta gratuita!">
<meta property="og:type" content="website">
<meta property="og:image" content="https://calculadora-shopee.vercel.app/og-image.png">

<!-- Favicon (ícone da aba) -->
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🧮</text></svg>">

<style>
  * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
  body {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
    min-height: 100vh;
    padding: 20px;
    display: flex;
    justify-content: center;
    align-items: flex-start;
  }
  .container {
    background: #fff;
    border-radius: 24px;
    box-shadow: 0 30px 100px rgba(0,0,0,0.4);
    max-width: 1100px;
    width: 100%;
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #ee4d2d 0%, #ff6b6b 50%, #f7931e 100%);
    color: #fff;
    padding: 40px 30px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .header::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
    animation: pulse 4s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); opacity: 0.5; }
    50% { transform: scale(1.1); opacity: 0.8; }
  }
  .header h1 { 
    font-size: 36px; 
    margin-bottom: 10px; 
    font-weight: 800;
    position: relative;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
  }
  .header p { 
    opacity: 0.95; 
    font-size: 16px; 
    position: relative;
  }
  .header .badge {
    display: inline-block;
    background: rgba(255,255,255,0.25);
    padding: 6px 16px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 12px;
    backdrop-filter: blur(10px);
    position: relative;
  }
  .content { padding: 40px; }
  
  .card {
    background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);
    border-radius: 16px;
    padding: 28px;
    margin-bottom: 25px;
    border: 1px solid #e9ecef;
    box-shadow: 0 4px 20px rgba(0,0,0,0.04);
    transition: transform 0.2s;
  }
  .card:hover { transform: translateY(-2px); }
  .card-title {
    font-size: 17px;
    font-weight: 700;
    color: #212529;
    margin-bottom: 22px;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .card-title .icon {
    font-size: 24px;
    background: linear-gradient(135deg, #ee4d2d, #ff6b6b);
    width: 40px;
    height: 40px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fff;
  }
  
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
  }
  .field { display: flex; flex-direction: column; }
  .field label {
    font-size: 13px;
    font-weight: 600;
    color: #495057;
    margin-bottom: 8px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .field label small { 
    color: #868e96; 
    font-weight: 400; 
    display: block; 
    margin-top: 4px;
    font-size: 11px;
    text-transform: none;
    letter-spacing: 0;
  }
  .field input {
    padding: 14px 16px;
    border: 2px solid #dee2e6;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 500;
    transition: all 0.2s;
    background: #fff;
  }
  .field input:focus {
    outline: none;
    border-color: #ee4d2d;
    box-shadow: 0 0 0 4px rgba(238,77,45,0.15);
    transform: translateY(-1px);
  }
  
  .btn {
    background: linear-gradient(135deg, #ee4d2d 0%, #ff6b6b 100%);
    color: #fff;
    border: none;
    padding: 20px 30px;
    font-size: 18px;
    font-weight: 700;
    border-radius: 14px;
    cursor: pointer;
    width: 100%;
    margin-top: 15px;
    transition: all 0.3s;
    box-shadow: 0 10px 30px rgba(238,77,45,0.35);
    text-transform: uppercase;
    letter-spacing: 1px;
  }
  .btn:hover { 
    transform: translateY(-4px); 
    box-shadow: 0 15px 40px rgba(238,77,45,0.5);
  }
  .btn:active { transform: translateY(-1px); }
  
  .result {
    margin-top: 35px;
    display: none;
  }
  .result.show { display: block; animation: slideUp 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
  @keyframes slideUp { 
    from { opacity: 0; transform: translateY(40px); } 
    to { opacity: 1; transform: translateY(0); } 
  }
  
  .result-title {
    text-align: center;
    font-size: 28px;
    font-weight: 800;
    color: #212529;
    margin-bottom: 30px;
    position: relative;
  }
  .result-title::after {
    content: '';
    display: block;
    width: 80px;
    height: 4px;
    background: linear-gradient(90deg, #ee4d2d, #ff6b6b);
    margin: 12px auto 0;
    border-radius: 2px;
  }
  
  .kpi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
    margin-bottom: 25px;
  }
  .kpi {
    background: #fff;
    border-radius: 14px;
    padding: 20px;
    text-align: center;
    border: 2px solid #e9ecef;
    transition: all 0.3s;
  }
  .kpi:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  }
  .kpi .kpi-icon { font-size: 28px; margin-bottom: 8px; }
  .kpi .kpi-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #868e96;
    font-weight: 600;
    margin-bottom: 6px;
  }
  .kpi .kpi-value {
    font-size: 24px;
    font-weight: 800;
    color: #212529;
  }
  .kpi.primary { border-color: #ee4d2d; background: linear-gradient(135deg, #fff5f2, #fff); }
  .kpi.primary .kpi-value { color: #ee4d2d; font-size: 28px; }
  .kpi.success { border-color: #40c057; background: linear-gradient(135deg, #f1f8e9, #fff); }
  .kpi.success .kpi-value { color: #2b8a3e; }
  .kpi.info { border-color: #339af0; background: linear-gradient(135deg, #e7f5ff, #fff); }
  .kpi.info .kpi-value { color: #1971c2; }
  .kpi.warning { border-color: #fcc419; background: linear-gradient(135deg, #fff9db, #fff); }
  .kpi.warning .kpi-value { color: #e67700; }
  
  .price-card {
    background: linear-gradient(135deg, #ee4d2d 0%, #ff6b6b 50%, #f7931e 100%);
    color: #fff;
    padding: 35px;
    border-radius: 18px;
    text-align: center;
    margin-bottom: 25px;
    box-shadow: 0 15px 40px rgba(238,77,45,0.35);
    position: relative;
    overflow: hidden;
  }
  .price-card::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(255,255,255,0.15) 0%, transparent 60%);
  }
  .price-card .label { 
    font-size: 14px; 
    opacity: 0.95; 
    text-transform: uppercase;
    letter-spacing: 2px;
    font-weight: 600;
    position: relative;
  }
  .price-card .value { 
    font-size: 56px; 
    font-weight: 800; 
    margin-top: 12px;
    position: relative;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
  }
  .price-card .sub {
    font-size: 14px;
    opacity: 0.9;
    margin-top: 8px;
    position: relative;
  }
  
  .breakdown-card {
    background: #fff;
    border-radius: 16px;
    padding: 28px;
    margin-bottom: 20px;
    border: 2px solid #e9ecef;
  }
  .breakdown-title {
    font-size: 18px;
    font-weight: 700;
    color: #212529;
    margin-bottom: 20px;
    padding-bottom: 12px;
    border-bottom: 2px solid #e9ecef;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  
  .row {
    display: flex;
    justify-content: space-between;
    padding: 12px 0;
    border-bottom: 1px solid #f1f3f5;
    font-size: 14px;
    align-items: center;
  }
  .row:last-child { border-bottom: none; }
  .row .label { color: #495057; font-weight: 500; }
  .row .value { font-weight: 700; color: #212529; }
  .row.negative .value { color: #fa5252; }
  .row.positive .value { color: #40c057; }
  .row.total {
    font-size: 18px;
    font-weight: 700;
    border-top: 3px solid #ee4d2d;
    margin-top: 10px;
    padding-top: 18px;
  }
  .row.total .label { color: #212529; }
  .row.total .value { color: #40c057; font-size: 22px; }
  
  .bar-chart { margin: 20px 0; }
  .bar-item { margin-bottom: 12px; }
  .bar-label {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    margin-bottom: 6px;
    font-weight: 600;
  }
  .bar-label .name { color: #495057; }
  .bar-label .percent { color: #868e96; }
  .bar-track {
    height: 10px;
    background: #f1f3f5;
    border-radius: 5px;
    overflow: hidden;
  }
  .bar-fill {
    height: 100%;
    border-radius: 5px;
    transition: width 1s cubic-bezier(0.16, 1, 0.3, 1);
  }
  .bar-fill.custo { background: linear-gradient(90deg, #868e96, #adb5bd); }
  .bar-fill.shopee { background: linear-gradient(90deg, #ee4d2d, #ff6b6b); }
  .bar-fill.imposto { background: linear-gradient(90deg, #fcc419, #ffd43b); }
  .bar-fill.ads { background: linear-gradient(90deg, #339af0, #5c7cfa); }
  .bar-fill.lucro { background: linear-gradient(90deg, #40c057, #69db7c); }
  
  .roas-card {
    background: linear-gradient(135deg, #339af0 0%, #5c7cfa 100%);
    color: #fff;
    padding: 30px;
    border-radius: 18px;
    text-align: center;
    margin-top: 20px;
    box-shadow: 0 15px 40px rgba(51,154,240,0.35);
    position: relative;
    overflow: hidden;
  }
  .roas-card::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 60%);
  }
  .roas-card .label { 
    font-size: 14px; 
    opacity: 0.95; 
    text-transform: uppercase;
    letter-spacing: 2px;
    font-weight: 600;
    position: relative;
  }
  .roas-card .value { 
    font-size: 48px; 
    font-weight: 800; 
    margin-top: 12px;
    position: relative;
  }
  .roas-card .info { 
    font-size: 14px; 
    margin-top: 12px; 
    opacity: 0.9;
    position: relative;
  }
  
  .sim-card {
    background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
    border-radius: 16px;
    padding: 28px;
    margin-top: 20px;
    border: 2px solid #dee2e6;
  }
  .sim-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
    margin-top: 15px;
  }
  .sim-item {
    background: #fff;
    padding: 18px;
    border-radius: 12px;
    text-align: center;
    border-left: 4px solid #ee4d2d;
  }
  .sim-item .sim-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #868e96;
    font-weight: 600;
    margin-bottom: 6px;
  }
  .sim-item .sim-value {
    font-size: 22px;
    font-weight: 800;
    color: #212529;
  }
  
  .alert {
    padding: 18px 22px;
    border-radius: 12px;
    font-size: 14px;
    margin-top: 20px;
    line-height: 1.6;
    border-left: 5px solid;
    font-weight: 500;
  }
  .alert.warning {
    background: #fff9db;
    border-left-color: #fcc419;
    color: #e67700;
  }
  .alert.danger {
    background: #ffe3e3;
    border-left-color: #fa5252;
    color: #c92a2a;
  }
  .alert.success {
    background: #d3f9d8;
    border-left-color: #40c057;
    color: #2b8a3e;
  }
  
  .footer {
    background: linear-gradient(135deg, #212529 0%, #343a40 100%);
    color: #fff;
    padding: 30px;
    text-align: center;
    margin-top: 30px;
  }
  .footer .creator {
    font-size: 14px;
    opacity: 0.8;
    margin-bottom: 8px;
  }
  .footer .name {
    font-size: 22px;
    font-weight: 800;
    background: linear-gradient(90deg, #ee4d2d, #ff6b6b, #f7931e);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 10px;
  }
  .footer .instagram {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(255,255,255,0.1);
    padding: 10px 20px;
    border-radius: 30px;
    font-size: 15px;
    font-weight: 600;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255,255,255,0.2);
    text-decoration: none;
    color: #fff;
    transition: all 0.2s;
  }
  .footer .instagram:hover {
    background: rgba(255,255,255,0.2);
    transform: translateY(-2px);
  }
  .footer .instagram::before {
    content: '📸';
    font-size: 18px;
  }
  .footer .tagline {
    font-size: 12px;
    opacity: 0.6;
    margin-top: 15px;
    font-style: italic;
  }
  
  @media (max-width: 600px) {
    .content { padding: 20px; }
    .header h1 { font-size: 26px; }
    .price-card .value { font-size: 40px; }
    .kpi .kpi-value { font-size: 20px; }
  }
</style>
</head>
<body>
<div class="container">
  <div class="header">
    <h1>🧮 Calculadora Shopee Pro</h1>
    <p>Calcule preço ideal, lucro e ROAS com taxas reais</p>
    <div class="badge">✨ Versão Premium 2.0</div>
  </div>
  <div class="content">
    
    <div class="card">
      <div class="card-title">
        <span class="icon">💰</span>
        Custos do Produto
      </div>
      <div class="grid">
        <div class="field">
          <label>Custo do Produto (R$)
            <small>Quanto você pagou no produto</small>
          </label>
          <input type="number" id="custo" step="0.01" placeholder="0,00" value="30">
        </div>
        <div class="field">
          <label>Embalagem / Caixa (R$)
            <small>Caixa, etiqueta, fita, etc</small>
          </label>
          <input type="number" id="embalagem" step="0.01" placeholder="0,00" value="2">
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span class="icon">📊</span>
        Taxas Shopee (Baseado no seu pedido real)
      </div>
      <div class="grid">
        <div class="field">
          <label>Comissão Shopee (%)
            <small>Padrão: 18%</small>
          </label>
          <input type="number" id="taxaShopee" step="0.01" placeholder="0" value="18">
        </div>
        <div class="field">
          <label>Taxa de Serviço (%)
            <small>Frete grátis: ~7%</small>
          </label>
          <input type="number" id="comissao" step="0.01" placeholder="0" value="7">
        </div>
        <div class="field">
          <label>Taxa Fixa (R$)
            <small>Recarga automática: R$ 1,55</small>
          </label>
          <input type="number" id="taxaFixa" step="0.01" placeholder="0,00" value="1.55">
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span class="icon"></span>
        Impostos e Lucro
      </div>
      <div class="grid">
        <div class="field">
          <label>Imposto Nota Fiscal (%)
            <small>MEI: 0%, Simples: 4-6%</small>
          </label>
          <input type="number" id="imposto" step="0.01" placeholder="0" value="6">
        </div>
        <div class="field">
          <label>Lucro Líquido Desejado (%)
            <small>Margem sobre o preço de venda</small>
          </label>
          <input type="number" id="lucro" step="0.01" placeholder="0" value="20">
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">
        <span class="icon"></span>
        Marketing (Ads)
      </div>
      <div class="grid">
        <div class="field">
          <label>Investimento em Ads por venda (R$)
            <small>Quanto gasta em ads para fazer 1 venda</small>
          </label>
          <input type="number" id="ads" step="0.01" placeholder="0,00" value="5">
        </div>
      </div>
    </div>

    <button class="btn" onclick="calcular()">🚀 CALCULAR PREÇO IDEAL</button>

    <div class="result" id="resultado">
      <div class="result-title">📈 Resultado da Análise Completa</div>
      
      <div class="kpi-grid">
        <div class="kpi primary">
          <div class="kpi-icon">💵</div>
          <div class="kpi-label">Preço de Venda</div>
          <div class="kpi-value" id="kpiPreco">R$ 0</div>
        </div>
        <div class="kpi success">
          <div class="kpi-icon">💰</div>
          <div class="kpi-label">Lucro Líquido</div>
          <div class="kpi-value" id="kpiLucro">R$ 0</div>
        </div>
        <div class="kpi info">
          <div class="kpi-icon">📊</div>
          <div class="kpi-label">ROAS</div>
          <div class="kpi-value" id="kpiRoas">0x</div>
        </div>
        <div class="kpi warning">
          <div class="kpi-icon"></div>
          <div class="kpi-label">Markup</div>
          <div class="kpi-value" id="kpiMarkup">0%</div>
        </div>
      </div>

      <div class="price-card">
        <div class="label">💎 Preço de Venda Ideal na Shopee</div>
        <div class="value" id="precoVenda">R$ 0,00</div>
        <div class="sub" id="precoSub">Com margem de lucro garantida</div>
      </div>

      <div class="breakdown-card">
        <div class="breakdown-title">💸 Demonstrativo Detalhado de Custos</div>
        <div class="row"><span class="label">💼 Custo do produto</span><span class="value" id="rCusto">-</span></div>
        <div class="row"><span class="label">📦 Embalagem</span><span class="value" id="rEmb">-</span></div>
        <div class="row negative"><span class="label">🔒 Taxa Fixa (Recarga Automática)</span><span class="value" id="rTaxaFixa">-</span></div>
        <div class="row negative"><span class="label">🏪 Comissão Shopee (<span id="pTShopee">0</span>%)</span><span class="value" id="rTShopee">-</span></div>
        <div class="row negative"><span class="label">🚚 Taxa de Serviço (<span id="pComissao">0</span>%)</span><span class="value" id="rComissao">-</span></div>
        <div class="row negative"><span class="label"> Imposto (<span id="pImposto">0</span>%)</span><span class="value" id="rImposto">-</span></div>
        <div class="row negative"><span class="label">📢 Investimento em Ads</span><span class="value" id="rAds">-</span></div>
        <div class="row total"><span class="label">💵 SEU LUCRO LÍQUIDO POR VENDA</span><span class="value" id="rLucro">-</span></div>
      </div>

      <div class="breakdown-card">
        <div class="breakdown-title">📊 Distribuição do Preço de Venda</div>
        <div class="bar-chart" id="barChart"></div>
      </div>

      <div class="breakdown-card">
        <div class="breakdown-title">🎯 Indicadores Financeiros Completos</div>
        <div class="row"><span class="label">Margem de lucro real</span><span class="value positive" id="rMargem">-</span></div>
        <div class="row"><span class="label">Markup aplicado sobre o custo</span><span class="value" id="rMarkup">-</span></div>
        <div class="row"><span class="label">Custo total operacional por venda</span><span class="value" id="rCustoTotal">-</span></div>
        <div class="row"><span class="label">Percentual total de taxas Shopee</span><span class="value negative" id="rTaxasTotal">-</span></div>
        <div class="row"><span class="label">ROI (Retorno sobre Investimento)</span><span class="value" id="rRoi">-</span></div>
        <div class="row"><span class="label">Ponto de Equilíbrio (Break-even)</span><span class="value" id="rBreakEven">-</span></div>
        <div class="row"><span class="label">Preço mínimo para não ter prejuízo</span><span class="value negative" id="rMinimo">-</span></div>
      </div>

      <div class="roas-card">
        <div class="label">📊 ROAS - Retorno sobre Investimento em Ads</div>
        <div class="value" id="roas">0x</div>
        <div class="info" id="roasInfo">Receita ÷ Investimento em Ads</div>
      </div>

      <div class="sim-card">
        <div class="breakdown-title">🎯 Simulação de Metas Mensais</div>
        <div class="sim-grid">
          <div class="sim-item">
            <div class="sim-label">10 Vendas/mês</div>
            <div class="sim-value" id="sim10">R$ 0</div>
          </div>
          <div class="sim-item">
            <div class="sim-label">30 Vendas/mês</div>
            <div class="sim-value" id="sim30">R$ 0</div>
          </div>
          <div class="sim-item">
            <div class="sim-label">50 Vendas/mês</div>
            <div class="sim-value" id="sim50">R$ 0</div>
          </div>
          <div class="sim-item">
            <div class="sim-label">100 Vendas/mês</div>
            <div class="sim-value" id="sim100">R$ 0</div>
          </div>
        </div>
      </div>

      <div class="alert" id="alerta" style="display:none;"></div>
    </div>
  </div>

  <div class="footer">
    <div class="creator">Criado por</div>
    <div class="name">Jhennifer Bicalho</div>
    <a href="https://instagram.com/jhennifer.bicalho" target="_blank" class="instagram">@jhennifer.bicalho</a>
    <div class="tagline">💡 Transformando dados em decisões inteligentes para vendedores Shopee</div>
  </div>
</div>

<script>
function formatBRL(v) {
  return v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
}

function calcular() {
  const custo = parseFloat(document.getElementById('custo').value) || 0;
  const embalagem = parseFloat(document.getElementById('embalagem').value) || 0;
  const taxaFixa = parseFloat(document.getElementById('taxaFixa').value) || 0;
  const taxaShopee = parseFloat(document.getElementById('taxaShopee').value) || 0;
  const comissao = parseFloat(document.getElementById('comissao').value) || 0;
  const imposto = parseFloat(document.getElementById('imposto').value) || 0;
  const lucroDesejado = parseFloat(document.getElementById('lucro').value) || 0;
  const ads = parseFloat(document.getElementById('ads').value) || 0;

  const totalPercent = taxaShopee + comissao + imposto + lucroDesejado;

  if (totalPercent >= 100) {
    alert('⚠️ A soma das porcentagens (Taxas + Imposto + Lucro) é maior ou igual a 100%. Impossível calcular. Ajuste os valores.');
    return;
  }

  const custosFixosReais = custo + embalagem + ads + taxaFixa;
  const divisor = 1 - (totalPercent / 100);
  const precoVenda = custosFixosReais / divisor;

  const vTaxaShopee = precoVenda * (taxaShopee / 100);
  const vComissao = precoVenda * (comissao / 100);
  const vImposto = precoVenda * (imposto / 100);
  const lucroLiquido = precoVenda * (lucroDesejado / 100);
  
  const custoTotalOperacional = custo + embalagem + taxaFixa + vTaxaShopee + vComissao + vImposto + ads;
  const taxasTotalPercent = taxaShopee + comissao + imposto;
  const markup = custo > 0 ? ((precoVenda / custo) - 1) * 100 : 0;
  const roas = ads > 0 ? precoVenda / ads : 0;
  
  const investimentoTotal = custo + embalagem + ads;
  const roi = investimentoTotal > 0 ? ((lucroLiquido - ads) / investimentoTotal) * 100 : 0;
  
  const breakEven = lucroLiquido > 0 ? Math.ceil(1000 / lucroLiquido) : 0;
  
  const precoMinimo = (custo + embalagem + ads + taxaFixa) / (1 - (taxasTotalPercent / 100));

  document.getElementById('kpiPreco').textContent = formatBRL(precoVenda);
  document.getElementById('kpiLucro').textContent = formatBRL(lucroLiquido);
  document.getElementById('kpiRoas').textContent = ads > 0 ? roas.toFixed(1) + 'x' : 'N/A';
  document.getElementById('kpiMarkup').textContent = markup.toFixed(0) + '%';

  document.getElementById('precoVenda').textContent = formatBRL(precoVenda);
  document.getElementById('precoSub').textContent = `Lucro de ${lucroDesejado.toFixed(1)}% por venda = ${formatBRL(lucroLiquido)}`;

  document.getElementById('rCusto').textContent = formatBRL(custo);
  document.getElementById('rEmb').textContent = formatBRL(embalagem);
  document.getElementById('rTaxaFixa').textContent = '- ' + formatBRL(taxaFixa);
  document.getElementById('pTShopee').textContent = taxaShopee;
  document.getElementById('rTShopee').textContent = '- ' + formatBRL(vTaxaShopee);
  document.getElementById('pComissao').textContent = comissao;
  document.getElementById('rComissao').textContent = '- ' + formatBRL(vComissao);
  document.getElementById('pImposto').textContent = imposto;
  document.getElementById('rImposto').textContent = '- ' + formatBRL(vImposto);
  document.getElementById('rAds').textContent = '- ' + formatBRL(ads);
  document.getElementById('rLucro').textContent = formatBRL(lucroLiquido);

  document.getElementById('rMargem').textContent = lucroDesejado.toFixed(2) + '%';
  document.getElementById('rMarkup').textContent = markup.toFixed(1) + '%';
  document.getElementById('rCustoTotal').textContent = formatBRL(custoTotalOperacional);
  document.getElementById('rTaxasTotal').textContent = taxasTotalPercent.toFixed(2) + '%';
  document.getElementById('rRoi').textContent = roi.toFixed(1) + '%';
  document.getElementById('rBreakEven').textContent = breakEven + ' vendas (para R$ 1.000 de custos fixos)';
  document.getElementById('rMinimo').textContent = formatBRL(precoMinimo);

  if (ads > 0) {
    document.getElementById('roas').textContent = roas.toFixed(2) + 'x';
    document.getElementById('roasInfo').textContent = `A cada R$ 1,00 em ads, voltam R$ ${roas.toFixed(2)} em vendas`;
  } else {
    document.getElementById('roas').textContent = 'N/A';
    document.getElementById('roasInfo').textContent = 'Informe o investimento em Ads para calcular o ROAS';
  }

  const chart = document.getElementById('barChart');
  const pctCusto = ((custo + embalagem) / precoVenda) * 100;
  const pctShopee = ((vTaxaShopee + vComissao + taxaFixa) / precoVenda) * 100;
  const pctImposto = (vImposto / precoVenda) * 100;
  const pctAds = (ads / precoVenda) * 100;
  const pctLucro = (lucroLiquido / precoVenda) * 100;
  
  chart.innerHTML = `
    <div class="bar-item">
      <div class="bar-label"><span class="name">💼 Custo do Produto + Embalagem</span><span class="percent">${pctCusto.toFixed(1)}%</span></div>
      <div class="bar-track"><div class="bar-fill custo" style="width: ${pctCusto}%"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-label"><span class="name"> Taxas Shopee (Comissão + Serviço + Fixa)</span><span class="percent">${pctShopee.toFixed(1)}%</span></div>
      <div class="bar-track"><div class="bar-fill shopee" style="width: ${pctShopee}%"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-label"><span class="name">📋 Imposto</span><span class="percent">${pctImposto.toFixed(1)}%</span></div>
      <div class="bar-track"><div class="bar-fill imposto" style="width: ${pctImposto}%"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-label"><span class="name">📢 Ads</span><span class="percent">${pctAds.toFixed(1)}%</span></div>
      <div class="bar-track"><div class="bar-fill ads" style="width: ${pctAds}%"></div></div>
    </div>
    <div class="bar-item">
      <div class="bar-label"><span class="name">💵 Seu Lucro Líquido</span><span class="percent">${pctLucro.toFixed(1)}%</span></div>
      <div class="bar-track"><div class="bar-fill lucro" style="width: ${pctLucro}%"></div></div>
    </div>
  `;

  document.getElementById('sim10').textContent = formatBRL(lucroLiquido * 10);
  document.getElementById('sim30').textContent = formatBRL(lucroLiquido * 30);
  document.getElementById('sim50').textContent = formatBRL(lucroLiquido * 50);
  document.getElementById('sim100').textContent = formatBRL(lucroLiquido * 100);

  const alerta = document.getElementById('alerta');
  if (lucroLiquido <= 0) {
    alerta.style.display = 'block';
    alerta.className = 'alert danger';
    alerta.innerHTML = '🚨 <b>Atenção:</b> O lucro líquido está zerado ou negativo. O preço calculado não cobre os custos. Revise suas taxas ou aumente a margem desejada.';
  } else if (ads > 0 && roas < 3) {
    alerta.style.display = 'block';
    alerta.className = 'alert warning';
    alerta.innerHTML = '⚠️ <b>ROAS Baixo:</b> Um ROAS saudável na Shopee geralmente fica acima de 3x (ideal 4x a 5x). Considere otimizar seus anúncios ou aumentar ligeiramente o preço.';
  } else if (ads > 0 && roas >= 3 && roas < 5) {
    alerta.style.display = 'block';
    alerta.className = 'alert success';
    alerta.innerHTML = '✅ <b>Bom resultado!</b> Seu ROAS está saudável e o lucro está positivo. Continue monitorando e otimizando seus anúncios.';
  } else if (ads > 0 && roas >= 5) {
    alerta.style.display = 'block';
    alerta.className = 'alert success';
    alerta.innerHTML = '🌟 <b>Excelente!</b> ROAS acima de 5x é considerado outstanding! Seus anúncios estão performando muito bem.';
  } else {
    alerta.style.display = 'none';
  }

  document.getElementById('resultado').classList.add('show');
  
  setTimeout(() => {
    document.getElementById('resultado').scrollIntoView({ behavior: 'smooth', block: 'start' });
  }, 100);
}

window.addEventListener('load', calcular);
</script>
</body>
</html>
