# Arabic Subtitle Fixer (beta)
Convert SRT and WebVTT, and fix common Arabic subtitle problems. Rule-based, no AI.
Endpoints: GET /health, GET /v1/options, POST /v1/convert, POST /v1/inspect, POST /v1/fix.
Fix: Latin ? ; , to Arabic ؟ ؛ ، in Arabic lines, optional digit style, optional tatweel removal, Unicode direction marks (embed or mark), overlap trimming, report of short cues, fast reading speed and long lines.
Limits: not verified against specific players or editors. Does not translate or time-align audio. Free host may sleep (about 1 min cold start). MIT.
