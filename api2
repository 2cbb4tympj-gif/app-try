export default async function handler(req, res) {
  res.setHeader("Access-Control-Allow-Origin", "*");
  res.setHeader("Access-Control-Allow-Methods", "GET,OPTIONS");
  if (req.method === "OPTIONS") return res.status(200).end();

  const { action, q, symbol } = req.query;
  const headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36",
    "Accept": "application/json"
  };

  try {
    // 1. RICERCA LIBERA AZIONI MONDIALI
    if (action === "search") {
      const query = (q || "").trim();
      if (!query) return res.status(400).json({ error: "Inserisci un nome o un ticker." });

      const url = `https://query1.finance.yahoo.com/v1/finance/search?q=${encodeURIComponent(query)}&quotesCount=15&newsCount=0`;
      const r = await fetch(url, { headers });
      const data = await r.json();

      const quotes = (data.quotes || [])
        .filter(item => item.symbol && (item.quoteType === "EQUITY" || item.quoteType === "ETF"))
        .map(item => ({
          symbol: item.symbol,
          name: item.shortname || item.longname || item.symbol,
          exchange: item.exchDisp || item.exchange || "Mercato",
          type: item.quoteType
        }));

      return res.status(200).json({ quotes });
    }

    // 2. DATI DETTAGLIATI + STORICO 1 ANNO + CONVERSIONE IN EURO
    if (action === "quote") {
      const sym = (symbol || "").trim();
      if (!sym) return res.status(400).json({ error: "Simbolo mancante." });

      const chartUrl = `https://query1.finance.yahoo.com/v8/finance/chart/${encodeURIComponent(sym)}?range=1y&interval=1d`;
      const r = await fetch(chartUrl, { headers });
      const data = await r.json();

      const result = data?.chart?.result?.[0];
      if (!result) {
        return res.status(404).json({ error: "Titolo non trovato o dati momentaneamente non disponibili." });
      }

      const meta = result.meta || {};
      const quote = result.indicators?.quote?.[0] || {};
      const closes = (quote.close || []).filter(v => v !== null && v !== undefined);
      const highs = (quote.high || []).filter(v => v !== null && v !== undefined);
      const lows = (quote.low || []).filter(v => v !== null && v !== undefined);
      const opens = (quote.open || []).filter(v => v !== null && v !== undefined);

      if (closes.length < 2) {
        return res.status(404).json({ error: "Storico insufficiente per questo titolo." });
      }

      // Conversione valuta -> EUR
      const origCurrency = (meta.currency || "EUR").toUpperCase();
      let fxRate = 1;
      if (origCurrency !== "EUR") {
        const fxPair = `${origCurrency}EUR=X`;
        const fxRes = await fetch(`https://query1.finance.yahoo.com/v8/finance/chart/${encodeURIComponent(fxPair)}?range=5d&interval=1d`, { headers });
        const fxData = await fxRes.json();
        const fxPrice = fxData?.chart?.result?.[0]?.meta?.regularMarketPrice;
        if (fxPrice && fxPrice > 0) {
          fxRate = fxPrice;
        }
      }

      const toEur = (val) => (val != null ? Number(val) * fxRate : null);

      const currentOrig = meta.regularMarketPrice ?? closes[closes.length - 1];
      const prevCloseOrig = meta.chartPreviousClose ?? closes[closes.length - 2];
      const openOrig = opens[opens.length - 1] ?? prevCloseOrig;

      const idx1S = Math.max(0, closes.length - 6);
      const idx1M = Math.max(0, closes.length - 23);
      const idx1A = 0;

      const pct = (now, past) => (past && past !== 0 ? ((now - past) / past) * 100 : 0);

      const chg1G = pct(currentOrig, prevCloseOrig);
      const chg1S = pct(currentOrig, closes[idx1S]);
      const chg1M = pct(currentOrig, closes[idx1M]);
      const chg1A = pct(currentOrig, closes[idx1A]);

      const signalFrom = (p) => (p >= 1.5 ? "COMPRA" : p <= -1.5 ? "VENDI" : "ASPETTA");
      const score = chg1G * 0.15 + chg1S * 0.25 + chg1M * 0.30 + chg1A * 0.30;
      const overall = signalFrom(score);

      // Stato mercato
      const nowSec = Math.floor(Date.now() / 1000);
      const regPeriod = meta.currentTradingPeriod?.regular;
      const isOpen = regPeriod ? (nowSec >= regPeriod.start && nowSec <= regPeriod.end) : false;

      // Ultime 30 sedute in EUR per grafico
      const timestamps = result.timestamp || [];
      const history30 = [];
      const startSlice = Math.max(0, closes.length - 30);
      for (let i = startSlice; i < closes.length; i++) {
        const ts = timestamps[i] ? new Date(timestamps[i] * 1000).toLocaleDateString("it-IT", { day: "2-digit", month: "2-digit" }) : "";
        history30.push({ date: ts, priceEur: Number(toEur(closes[i]).toFixed(2)) });
      }

      return res.status(200).json({
        symbol: meta.symbol || sym,
        name: meta.shortName || meta.longName || sym,
        exchange: meta.fullExchangeName || meta.exchangeName || "Borsa",
        originalCurrency: origCurrency,
        fxRate: Number(fxRate.toFixed(4)),
        marketStatus: isOpen ? "Aperto" : "Chiuso",
        priceEur: Number(toEur(currentOrig).toFixed(2)),
        openEur: Number(toEur(openOrig).toFixed(2)),
        prevCloseEur: Number(toEur(prevCloseOrig).toFixed(2)),
        high1yEur: Number(toEur(Math.max(...highs)).toFixed(2)),
        low1yEur: Number(toEur(Math.min(...lows)).toFixed(2)),
        chg: {
          "1G": Number(chg1G.toFixed(2)),
          "1S": Number(chg1S.toFixed(2)),
          "1M": Number(chg1M.toFixed(2)),
          "1A": Number(chg1A.toFixed(2))
        },
        sig: {
          "1G": signalFrom(chg1G),
          "1S": signalFrom(chg1S),
          "1M": signalFrom(chg1M),
          "1A": signalFrom(chg1A)
        },
        overall,
        history30
      });
    }

    return res.status(400).json({ error: "Azione non valida." });
  } catch (err) {
    return res.status(500).json({ error: "Errore temporaneo nel recupero dati." });
  }
}
