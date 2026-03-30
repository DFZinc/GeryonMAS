# GeryonMAS
In Greek mythology Geryon was a 3 headed giant.

GeryonMAS is a multi agent system, compromising of "3 heads": Hermes, Tyche & Argus. The agents gather data via their designated and work in tendem, and feed data into an LLM pipeline, using DeepSeek R1.

The concept is simple but complex in execution: ARGUS scrapes for trends, data, information, and feeds it back to the LLM. Hermes scans volume and wallets to look at legitimate buying and trading, which in turn feeds back to the LLM to see if any of the data ARGUS found correlates to launches or buying trends. If and when there is a correlation in the data, the LLM uses Tyche to open positions (simulated) and uses Set TP/SL rules to trade & attempt to make profit.

Whilst a mutli-agentic system is not something new, and attempts have been made to build a similar setup, nothing that actually works outside of multi-million dollar companies or hedge/vc offices seems to exist. Primarily because:
* the amount of work involved in building a functional MAS is long, requires a lot of backend testing.
* there are an infinite number of approaches and ways to build one, and there is no "right" way, but hundreds of wrong ways..
* the knowledge needed for the agents to function successfully isn't common place
* The odds of building a MAS that can trade and make profit on consumer grade hardware consistently.. are well.. not favorable.. at all.

so why build Geryon MAS?
simple: because no one else has.
