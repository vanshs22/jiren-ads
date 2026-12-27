# Fixes applied

- Custom message button no longer crashes (fixed await db_call().get bug)
- OTP sending for +92 numbers improved: tries direct first, then proxies, with force_sms fallback
- Clearer error messages when OTP fails

Updated bot.py is included in the zip.
