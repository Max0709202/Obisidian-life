<%*
const prompt = await tp.system.prompt("What do you want to ask ChatGPT?");
const content = await tp.user.textGenerator(prompt);
const today = tp.date.now("YYYY-MM-DD");

let category = "general";
if (prompt.toLowerCase().includes("solana") || prompt.toLowerCase().includes("blockchain")) category = "blockchain";
else if (prompt.toLowerCase().includes("chatgpt") || prompt.toLowerCase().includes("ai")) category = "ai";

tR += `---
title: "${prompt}"
date: ${today}
tags: [${category}]
category: ${category}
---

# ${prompt}

## Summary
${content.slice(0, 200)}...

## Details
${content}
`;
%>
