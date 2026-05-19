# Erika Fashion · Home — sklad & predikce

**Live:** https://patrikpilous-dev.github.io/erikafashion-home/

Dashboard pro nákupčí kategorií Home & Beauty (povlečení, dárky, parfémy, aviváže, difuzéry).

## Sekce
1. KPI souhrn + parametry predikce
2. Podkategorie Home (6 podkategorií)
3. 🚨 Bottlenecks — vyprodá nejdřív (TOP 15)
4. Predikce per varianta — hlavní tabulka s reorder pointy a doporučenými objednávkami
5. 💀 Dead stock — kde leží peníze
6. Měsíční trend prodejů (sezónnost)

## Predikční vzorce
- **Daily sales** = prodáno za 12M / 365
- **Days of supply (DOS)** = sklad / daily_sales
- **Reorder point** = (lead_time + safety_stock_days) × daily_sales = 21 × daily_sales
- **Target stock** = target_dos × daily_sales = 60 × daily_sales
- **Doporučená objednávka** = max(0, target_stock − current_stock), jen pokud sklad < reorder point

Defaultní parametry (laditelné v `erikafashion_home_dashboard.py`):
- Lead time: 14 dní
- Safety stock: 7 dní
- Target days of supply: 60 dní
