ABDULLAH AI BACKEND — Android se setup

Yeh backend Abdullah app ke /health aur /api/chat endpoints provide karta hai.
Backend code tayyar hai, lekin URL tabhi milega jab ise hosting par deploy kiya jayega.

DEPLOY KARNE KE LIYE:
1) Is ZIP ko GitHub repository mein upload karein.
2) Render.com par account banayein aur New + > Web Service choose karein.
3) GitHub repository connect karein. Render ko render.yaml mil jayegi.
4) Environment Variables mein OPENAI_API_KEY add karein. Secret key sirf yahan rakhein; app ke HTML ya chat mein kabhi nahi.
5) Deploy complete hone par Render ek URL dega, misal: https://abdullah-ai-backend.onrender.com
6) Abdullah app > AI connection mein ye URL paste karein. Save connection dabayein, phir Test connection.

ZAROORI:
- Upar diya URL sirf misaal hai; aapka asal URL deploy ke baad milega.
- AI provider ki API key aur usage par charges ho sakte hain. Hosting free tier ki limits/sleep ho sakti hain.
- API key banane ke liye provider account aur billing/credits ki zaroorat ho sakti hai.
- Is backend se sirf AI chat active hoti hai. Phone ki tamam apps ka control is se nahi milta.
- API key kisi ko chat mein ya screenshot mein na bhejein.
