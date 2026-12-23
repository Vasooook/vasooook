<div align="center">

# Vasyl Symonovych

**Product engineer** · live software, account systems, and browser tools

Two public products. Source stays private. Each repository below is a showcase.

[![Crypto Machine](https://img.shields.io/badge/Crypto_Machine-crypto--machine.space-f08724?style=for-the-badge)](https://crypto-machine.space)
[![Type Translate](https://img.shields.io/badge/Type_Translate-Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/type-translate/klonnlegnegdpaeaanoakoheaclbomap)

</div>

---

## Public work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Crypto Machine</h3>
      <p>A futures reading service. One coin is checked on the 4-hour, 1-day, and 7-day horizons. A direction is published only when those checks clear the cutoff. An order is sent only to an exchange where a futures key is stored, and only while trading is on.</p>
      <p>
        <a href="https://crypto-machine.space"><img alt="Live site" src="https://img.shields.io/badge/Live-crypto--machine.space-f08724?style=flat-square"></a>
        <a href="https://crypto-machine.space/panel"><img alt="Guide" src="https://img.shields.io/badge/Guide-panel-060405?style=flat-square"></a>
        <a href="https://github.com/Vasooook/binance-ai-trading-bot"><img alt="Showcase" src="https://img.shields.io/badge/GitHub-showcase-181717?style=flat-square&logo=github"></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>Type Translate</h3>
      <p>A Chrome extension for translation while typing and on selected text. A live overlay appears next to the field. The translation is inserted with one click. The extension works only on sites the user turns on.</p>
      <p>
        <a href="https://chromewebstore.google.com/detail/type-translate/klonnlegnegdpaeaanoakoheaclbomap"><img alt="Chrome Web Store" src="https://img.shields.io/badge/Chrome_Web_Store-Type_Translate-4285F4?style=flat-square&logo=googlechrome&logoColor=white"></a>
        <a href="https://github.com/Vasooook/type-translate"><img alt="Showcase" src="https://img.shields.io/badge/GitHub-showcase-181717?style=flat-square&logo=github"></a>
      </p>
    </td>
  </tr>
</table>

---

## Crypto Machine

Live product: **[https://crypto-machine.space](https://crypto-machine.space)**  
Guide: **[https://crypto-machine.space/panel](https://crypto-machine.space/panel)**  
Showcase: **[github.com/Vasooook/binance-ai-trading-bot](https://github.com/Vasooook/binance-ai-trading-bot)**

Crypto Machine reads USDT perpetual futures and can send that reading to a Telegram chat the account administers. The public site is the product preview. The GitHub repository is documentation only.

### What a visitor can open

| Surface | What it is |
| --- | --- |
| [Landing](https://crypto-machine.space) | Product preview: the reading, venues, posts, trial, and plans |
| [Guide](https://crypto-machine.space/panel) | How a coin is read, what a post means, and when an order is sent |
| Cabinet | Account, keys, scan, Telegram settings, and billing after sign-in |

### How a coin is read

Each horizon runs the same independent checks. A direction is published only when the blend clears the cutoff. Below that, the horizon stays **flat**. The card names up to three reasons that can be verified. If an input is missing, that input is skipped.

| Input | What the reading uses it for |
| --- | --- |
| Price | Recent direction and place in the range for that horizon |
| Trade flow | Aggressive buying against aggressive selling |
| Funding | Crowd lean. Positive funding is not a buy signal |
| Open interest | Compression can mark a sharp move. It does not pick the side by itself |
| Book and location | Spread, swing map, and the window that matches the horizon |
| Headlines | Recorded when they name the coin. A headline does not flip the card |
| Liquidation map | Used only where the venue publishes one for that pair |

A reading uses **one exchange**. Prices from two venues are not combined. An account can enable Binance, Bybit, OKX, Bitget, and BingX.

### What can arrive in Telegram

| Post | Role |
| --- | --- |
| Scenario card | Three horizons. Direction, strength, target, and invalidation. No chart. The percent is a lean, not a win rate |
| Swing or scalp | One chart and one plan. If both qualify, the other is a single line. One setup post per coin |
| Briefing | Market context, at most once every four hours. It does not open a position |
| Headline flash | A news item, at most once an hour. It does not change a card |

### Account, trial, and orders

1. Create an account on [crypto-machine.space](https://crypto-machine.space).
2. Connect Telegram in the cabinet. That starts a **7-day trial**.
3. Store a futures key for each enabled exchange. The key can trade USDT perpetuals. It cannot withdraw or transfer.
4. Turn trading on only if orders should be sent.

| Access | Length | Price |
| --- | --- | --- |
| Trial | 7 days | Free, after Telegram is connected |
| Monthly | 30 days | 50 USDT |
| Yearly | 365 days | 500 USDT |

Payment is the exact USDT amount on the Tron network (TRC20) from the cabinet. The balance stays on the exchange. Withdrawals stay off.

**An order is sent only where a futures key is stored, and only while trading is on.** A post is a reading. It is not an order by itself.

> Not investment advice. A profit is possible. It is not promised. Futures can lose money, pay funding, or be liquidated.

---

## Type Translate

Chrome Web Store: **[Type Translate](https://chromewebstore.google.com/detail/type-translate/klonnlegnegdpaeaanoakoheaclbomap)**  
Showcase: **[github.com/Vasooook/type-translate](https://github.com/Vasooook/type-translate)**

Type Translate is a Manifest V3 extension for people who write across languages in the browser. Type in one language, review the translation, and insert it without leaving the page.

### What it does

| Action | Behaviour |
| --- | --- |
| While typing | A live overlay appears next to the field. Review the translation, then insert it with one click |
| On selection | Highlight text on an enabled site. A compact popup shows the translation |
| Site control | The extension works only on websites turned on in the toolbar. It stays off everywhere else by default |
| Languages | Source language can be detected. Typing and selection can use separate target languages |

It is built for chat, email, and forms on sites the user enables, including freelance and mail workflows.

### Plans published on the store

| Plan | Allowance |
| --- | --- |
| Trial | 20,000 characters free per device |
| Pro monthly | $9.99 / month, 500,000 characters |
| Pro yearly | $95.99 / year, up to 600,000 characters per month |

Sign-in is by email magic link. Checkout is handled by WayForPay. Store listing version at the time of this profile: **1.0.44**.

---

## Repository policy

| Repository | Visibility | Contents |
| --- | --- | --- |
| [vasooook](https://github.com/Vasooook/vasooook) | Public | This profile README |
| [binance-ai-trading-bot](https://github.com/Vasooook/binance-ai-trading-bot) | Public | Crypto Machine showcase. No application source |
| [type-translate](https://github.com/Vasooook/type-translate) | Public | Type Translate showcase. No application source |

Application source, keys, and production configuration stay in private repositories.

---

## Contact

| Channel | Link |
| --- | --- |
| Crypto Machine | [crypto-machine.space](https://crypto-machine.space) |
| Type Translate | [Chrome Web Store](https://chromewebstore.google.com/detail/type-translate/klonnlegnegdpaeaanoakoheaclbomap) |
| GitHub | [@Vasooook](https://github.com/Vasooook) |

<div align="center">

[![Crypto Machine preview](https://github-readme-stats.vercel.app/api/pin/?username=Vasooook&repo=binance-ai-trading-bot&hide_border=true&bg_color=060405&title_color=f08724&text_color=f5f5f5&icon_color=d5b465)](https://github.com/Vasooook/binance-ai-trading-bot)
[![Type Translate preview](https://github-readme-stats.vercel.app/api/pin/?username=Vasooook&repo=type-translate&hide_border=true&bg_color=060405&title_color=f08724&text_color=f5f5f5&icon_color=d5b465)](https://github.com/Vasooook/type-translate)

</div>
