# 🤖 Smart DevDocs RAG Agent
מערכת RAG מונחית-אירועים (Event-Driven) לשליפת מידע, תובנות והחלטות מתוך מסמכי תיעוד קוד.

## 🎯 מטרת הפרויקט
הפרויקט נועד לפתור את בעיית מעקב התיעוד שנוצרת בעבודה עם כלי Agentic Coding (כמו Cursor או Claude Code). המערכת סורקת קבצי Markdown, מאנדקסת אותם, ומאפשרת למפתחים לשאול שאלות ולקבל תשובות מדויקות. 
המערכת משלבת בין **חיפוש סמנטי** (Vector Search דרך Pinecone) לבין **שליפת נתונים מובנים** (Data Extraction דרך JSON) בעזרת **Router חכם** שמנתב את הבקשות בזמן אמת.

## 🚀 איך להריץ את הפרויקט
1. יש לשכפל את הריפוזיטורי (Clone).
2. יש להתקין את הספריות הנדרשות:
   `pip install llama-index gradio cohere pinecone-client python-dotenv nest_asyncio`
3. יש ליצור קובץ `.env` בתיקיית השורש ולהוסיף אליו את מפתחות ה-API:
   ```env
   COHERE_API_KEY=your_key_here
   PINECONE_API_KEY=your_key_here
   ```
4. יש להריץ את קובץ סביבת העבודה ולפתוח את הקישור ש-Gradio מייצר בדפדפן.

## 💡 דוגמאות לשאלות שה-Agent יודע לענות
* **שאלות נתונים מובנים:** "תן לי רשימה של כל ההחלטות הטכניות." / "אילו אזהרות הוגדרו בקוד?"
* **שאלות הבנה סמנטית:** "איך לקנפג את שרת ה-Jenkins?"
* **שאלות תרגום וזמן:** "What is the access token expiration time?"

---

## 📸 תוצאות המערכת (System Capabilities)

### 1. שליפת נתונים מובנים וניתוב חכם (Data Extraction & Routing)
המערכת מזהה בקשה לרשימה, מנתבת את השאלה למסלול ה-Structured, ושולפת את המידע מקובץ ה-JSON:
![Structured Data](./images/1_structured_data.png)

### 2. מניעת הזיות (Hallucination Prevention)
כאשר המידע לא קיים במסמכים (Pinecone או JSON), ה-Agent לא ממציא תשובה, אלא מודיע במפורש שהמידע חסר:
![Hallucination Prevention](./images/2_hallucination_prevention.png)

### 3. חיפוש וקטורי ותרגום חוצה-שפות (Cross-Lingual Vector RAG)
המערכת יודעת לקבל שאלה באנגלית, לאתר את הווקטורים המתאימים ב-Pinecone, ולתרגם את התשובה לעברית תקנית בהתאם להנחיות ה-System Prompt:
![Vector Search and Translation](./images/3_vector_translation.png)

---

## 🏗️ תרשים זרימה - ארכיטקטורת ה-Workflow

```mermaid
graph TD
    A([StartEvent: User Query]) --> B[Step 1: route_query]
    B -->|LLM decides route| C{RouteEvent}
    
    C -->|route_type: 'structured'| D1[Step 2: fetch_data]
    C -->|route_type: 'vector'| D2[Step 2: fetch_data]
    
    D1 -->|Read JSON| E1[(extracted_data.json)]
    D2 -->|Semantic Search| E2[(Pinecone Vector DB)]
    
    E1 --> F(RetrievedNodesEvent)
    E2 --> F(RetrievedNodesEvent)
    
    F --> G[Step 3: synthesize_answer]
    G -->|Prompt + Context| H((Cohere LLM))
    H --> I([StopEvent: Final Hebrew Answer])
```

---

## 🔍 רפלקציה (Reflection)
**על אילו שאלות ה-Agent התקשה לענות? האם שינוי קטן בפיתוח השפיע?**
במהלך הפיתוח, זיהיתי אתגר בחיפוש "Cross-Lingual". ה-Agent התקשה כאשר קבצי התיעוד (Markdown) היו באנגלית, אבל המשתמש שאל מושג טכני בעברית (למשל: "מהו זמן התפוגה של האסימון?"). החיפוש הווקטורי התקשה למצוא את ההקשר במדויק. 
השינוי הקטן שפתר את זה היה הוספת משפט ממוקד ב-System Prompt: *"המסמכים המצורפים עשויים להיות באנגלית, עליך לתרגם את המידע ולענות בעברית."* 
ברגע שההנחיה הזו נוספה, התאפשר לשאול מושגים טכניים באנגלית (כמו *"What is the access token expiration time?"*), ה-Agent שלף את ההקשר באנגלית מ-Pinecone, ותרגם את התשובה לעברית תקנית למשתמש. זה שיפר את איכות המערכת מקצה לקצה.
