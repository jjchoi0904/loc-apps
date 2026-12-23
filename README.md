# loc-apps
Home-screen launchers for LOC staff iPads (icon + full screen). **Public repo: no code, no secrets, no app addresses.**
The Apps Script web-app id is added after `#` on each iPad when the icon is added to the Home Screen.
- `order/` — ORDER (LIQUORLAND ORDER APP · CH2)
- `delivery/` — DELIVERY (LIQUORLAND DELIVERY staff app · CH4 · icon from liquorland-delivery delivery/_assets)

Both pages re-open themselves when the app sends `{locApp:'reload'}` (new version → Update now). Only google.com / googleusercontent.com may send it.
- `wholesale/` — WHOLESALE (LOC Wholesale shop app · CH2 · R-128)
- `desk/` — DESK (LIQUOR Order Desk · Jin only · CH1 · icon from order-liquor/_assets · R-130)
- `payroll/` — PAYROLL (Payroll Desk · Jin only · CH3 · R-241 · Google login · icon from liquorland-delivery payroll/_assets)
- `schedule/` — SCHEDULE (Schedule Desk · Jin only · CH3 · same web app as PAYROLL with ?app=schedule · icon from liquorland-delivery payroll/_assets)
- `reports/` — REPORTS (Reports app · Sales tab · Jin only · CH1 · Google login · icon from liquorland-delivery sales-report/_assets)
- `itemsales/` — ITEM SALES (Item Sales app · sales by item × store · CH1 · Google login · icon from liquorland-delivery sales-db/_assets)
- `hub/` — AGENT HUB home page + privacy policy (`hub/privacy.html`) for the Google OAuth Branding page (CH1). No app code or addresses.
