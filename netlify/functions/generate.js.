exports.handler = async (event) => {
  const json = (statusCode, obj) => ({
    statusCode,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(obj),
  });
  if (event.httpMethod !== "POST") return json(405, { error: "Yalnızca POST" });

  const key = process.env.GEMINI_API_KEY;
  if (!key) return json(500, { error: "GEMINI_API_KEY tanımlı değil" });

  const need = process.env.ACCESS_CODE;
  if (need && (event.headers["x-access-code"] || "") !== need) {
    return json(401, { error: "Erişim kodu yanlış" });
  }

  let prompt;
  try { prompt = JSON.parse(event.body || "{}").prompt; } catch (e) {}
  if (typeof prompt !== "string" || !prompt.trim()) return json(400, { error: "prompt eksik" });
  if (prompt.length > 60000) return json(413, { error: "Metin çok uzun" });

  const model = process.env.GEMINI_MODEL || "gemini-2.5-flash";
  try {
    const r = await fetch(
      "https://generativelanguage.googleapis.com/v1beta/models/" + model + ":generateContent",
      {
        method: "POST",
        headers: { "x-goog-api-key": key, "content-type": "application/json" },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }],
          generationConfig: {
            maxOutputTokens: 6000,
            responseMimeType: "application/json",
            thinkingConfig: { thinkingBudget: 0 },
          },
        }),
      }
    );
    const data = await r.json();
    if (!r.ok) {
      return json(r.status === 429 ? 429 : 502, { error: (data.error && data.error.message) || "API hatası" });
    }
    const parts = (data.candidates && data.candidates[0] && data.candidates[0].content && data.candidates[0].content.parts) || [];
    const text = parts.map((p) => p.text || "").join("");
    if (!text) return json(502, { error: "Boş cevap geldi" });
    return json(200, { text });
  } catch (e) {
    return json(502, { error: "API'ye ulaşılamadı" });
  }
};
