# Deployment issues(STAR)

1) nextjs and vercel build adapter issue: 

2) iOS authentication issue: frontend hosted on vercel, backend on render and authentication done using jwt stored in a http-only cookie. app worked on android and windows but failed on iphone(safari and chrome). when added debug logs, identified that backend received req but auth cookie not arriving. this helped narrow down problem to cookie transmissn rather than jwt genertn; apple has an intelligent tracking prevention policy which restricts certain cross-site tracking and cookie behaviors(apple requires safari and other 3rd party browsers to use the same policy) to protect users' privacy and my app was dpdg on cross site cookies bcoz vercel and render on diff sites; considered solutions like custom domain(places both frontend and backend under same registrable domain. dropped bcoz paid and free ones not trustworthy), reverse proxy(picked bcoz dont want to purchase and deployments were working for almost all devices); initially browser communicatg with frontend but on auth also commnctd with backend thus 3rd party cookie context; changed this by making vercel responsible for both frontend and handling api routing through reverse proxy rewrites(by adding changes to next.config.js(configuring vercel to fwd all req under /api/* to backend and changed frontend API base URL to /api so browser commncts with vercel origin)) thus browser sees one origin throughout the authentication flow, even though my app still has two separate hosting providers(which communicate in a sv-sv commncn)

    Auth debug: {
    origin: 'https://ai-job-tracker-interview-assistant.vercel.app',
    cookieReceived: false,
    userAgent: 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.7 Mobile/15E148 Safari/604.1'
    }

