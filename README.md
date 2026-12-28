# Himaksh Sharma

Final-year B.Tech CSE (AI/ML) student at SRM Institute of Science and Technology, Ghaziabad. I work mostly in Python, on machine learning, computer vision and the backend systems around them.

Contact: [himaksh009@gmail.com](mailto:himaksh009@gmail.com)

## Projects

**1. [PayRekha](https://github.com/Himakshsharma/payrekha)** ([demo](https://payrekha.streamlit.app))<br>
A payment guard for AI shopping agents. The agent can only propose a payment; fixed rules allow it, block it or ask the user. In a simulated benchmark of 45 attacks, 44 took money without the guard and 3 with it.<br>
*Python, FastAPI, PostgreSQL, Redis, React*

**2. [Stillspin](https://github.com/Himakshsharma/stillspin)** ([demo](https://stillspin.streamlit.app))<br>
Measures the speed and vibration of a fan or motor from a phone video, and says "Not sure" when the clip cannot settle it. Tested on generated clips so far; tests on real machines with a tachometer are next.<br>
*Python, OpenCV, SciPy, Streamlit*

**3. [Arrivo](https://github.com/Himakshsharma/ARRIVO)** ([demo](https://arrivo-eta.streamlit.app))<br>
Final-year team project. Predicts a truck shipment's arrival time and delay risk at dispatch, with the main reasons. On synthetic test data the average ETA error is 3.7 hours, against 5.1 for the planner's estimate.<br>
*Python, scikit-learn, SHAP, FastAPI, Streamlit*

**4. [Deadbolt](https://github.com/Himakshsharma/deadbolt)**<br>
Compares four ways of handling a flash sale in PostgreSQL, from a naive version that oversells to micro-batching. Batching had about 9 times the throughput of row locking in my benchmark.<br>
*Python, asyncio, asyncpg, FastAPI, PostgreSQL*

**5. [LAWTRACE](https://github.com/Himakshsharma/LAWTRACE)** ([demo](https://lawtrace.streamlit.app))<br>
Answers questions on Indian law in English or Hindi and cites the section used. It ranked the right section first for 49 of the 51 answerable questions in my development set.<br>
*Python, BM25, semantic search, Gemini, Streamlit*

**6. [Arogya](https://github.com/Himakshsharma/Arogya)** ([demo](https://arogya-rgjh.onrender.com))<br>
Helps a doctor and a deaf patient talk. A 3D avatar signs the doctor's words in Indian Sign Language, and the patient replies by signing, tapping symptoms or typing.<br>
*FastAPI, WebSockets, React, Three.js, MediaPipe*

**7. [SupplySight](https://github.com/Himakshsharma/supplysight)** ([demo](https://supplysight.streamlit.app))<br>
Flags risky purchase orders and forecasts material demand for a plant running SAP MM/PP. All data is synthetic.<br>
*Python, scikit-learn, FastAPI, Streamlit*

**8. [SPLICE](https://github.com/Himakshsharma/splice)** ([demo](https://splice-chi.vercel.app))<br>
Cuts the silent parts out of talking-head videos and shows every cut before you download the result.<br>
*FastAPI, Whisper, FFmpeg, React, TypeScript*

Earlier work: [Automated Price Tracker](https://github.com/Himakshsharma/Automated-price-tracker) and [ClipSmart](https://github.com/Himakshsharma/Clip-smart), an earlier command-line take on the same problem as SPLICE.

The demos run on free hosting and can take a minute to wake up.

## Tools I use

- **Languages:** Python, SQL, TypeScript, JavaScript
- **Machine learning:** scikit-learn, OpenCV, MediaPipe, Whisper, SHAP
- **Backend:** FastAPI, PostgreSQL, Redis, WebSockets
- **Frontend:** React, Three.js, Streamlit
- **Testing and deployment:** pytest, Docker, GitHub Actions
