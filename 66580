package com.dawood.jarvis;

import android.Manifest;
import android.app.Activity;
import android.app.ActivityManager;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.content.SharedPreferences;
import android.content.pm.PackageManager;
import android.content.pm.ResolveInfo;
import android.database.Cursor;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Canvas;
import android.graphics.DashPathEffect;
import android.graphics.Paint;
import android.graphics.Typeface;
import android.graphics.drawable.GradientDrawable;
import android.net.Uri;
import android.os.BatteryManager;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;
import android.os.SystemClock;
import android.provider.ContactsContract;
import android.provider.Settings;
import android.speech.RecognitionListener;
import android.speech.RecognizerIntent;
import android.speech.SpeechRecognizer;
import android.speech.tts.TextToSpeech;
import android.speech.tts.UtteranceProgressListener;
import android.telecom.TelecomManager;
import android.text.InputType;
import android.view.Gravity;
import android.view.View;
import android.view.ViewGroup;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ImageView;
import android.widget.LinearLayout;
import android.widget.ScrollView;
import android.widget.TextView;
import android.widget.Toast;

import org.json.JSONArray;
import org.json.JSONObject;

import java.io.BufferedReader;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.Iterator;
import java.util.List;
import java.util.Locale;

public class MainActivity extends Activity implements TextToSpeech.OnInitListener {

    // Fast Gemini models, tried in this order. If Google renames them, change only these lines.
    static final String[] MODELS = {"gemini-3.5-flash-lite", "gemini-2.5-flash-lite", "gemini-2.5-flash"};

    static final int BG = 0xFF060B14, CYAN = 0xFF4FB3FF, DEEP = 0xFF0F3A66,
            PANEL = 0xFF0B1626, EDGE = 0xFF1B6FB8, TXT = 0xFFBDE8FF;
    static final int MATCH = ViewGroup.LayoutParams.MATCH_PARENT;
    static final int WRAP = ViewGroup.LayoutParams.WRAP_CONTENT;

    static final String SYSTEM =
        "You are JARVIS, a friendly voice assistant on Dawood Sir's Android phone. "
      + "Always answer in the language the user speaks (Urdu in Urdu script, or English). "
      + "Keep 'say' very short: 1-2 sentences. Address him as Dawood Sir. "
      + "Reply ONLY with JSON: {\"say\":\"...\",\"action\":\"...\",\"target\":\"...\",\"text\":\"...\"}. "
      + "action is one of: none, call, whatsapp, open_app, search_youtube, search_web, scroll_down, scroll_up, back, home, click, answer_call. "
      + "call: target = contact name or phone number. "
      + "whatsapp: target = contact name or number, text = the message to send. "
      + "open_app: target = app name in English as shown on the phone (YouTube, Chrome, Facebook, WhatsApp...). "
      + "search_youtube: text = the search words. "
      + "search_web: use whenever he wants fresh information, news, facts, specs or a photo of something from the internet. "
      + "text = a clear search question (English if technical), target = the main subject name in English for a photo, for example 'Nvidia Blackwell GPU'. "
      + "For search_web, say = one short sentence that you are searching. "
      + "click: target = the visible text on screen to tap. "
      + "scroll_down means see further down the page, scroll_up means go back up. "
      + "For normal chat use action none and leave target and text empty.";

    SharedPreferences prefs;
    TextView log, clockTv, statTv, cardTxt;
    ScrollView scroll;
    EditText keyBox, ccBox;
    Button micBtn, langBtn;
    ImageView cardImg;
    LinearLayout card, settings;
    Reactor reactor;
    SpeechRecognizer recognizer;
    TextToSpeech tts;
    boolean ttsReady = false, conversation = false, speaking = false, resumed = false;
    final String[] langCodes = {"ur-PK", "hi-IN", "en-US"};
    final String[] langNames = {"اردو", "हिन्दी", "English"};
    int langIdx = 0;
    final Handler ui = new Handler(Looper.getMainLooper());
    final JSONArray history = new JSONArray();
    final SimpleDateFormat sdf = new SimpleDateFormat("HH:mm:ss", Locale.US);
    final SimpleDateFormat sdd = new SimpleDateFormat("EEE, d MMM yyyy", Locale.US);

    final Runnable tick = new Runnable() {
        @Override public void run() {
            updateStatus();
            ui.postDelayed(this, 1000);
        }
    };

    // ---------- UI helpers ----------

    int dp(int v) { return (int) (v * getResources().getDisplayMetrics().density); }

    GradientDrawable panel(int fill, int stroke) {
        GradientDrawable g = new GradientDrawable();
        g.setColor(fill);
        g.setStroke(dp(1), stroke);
        g.setCornerRadius(dp(12));
        return g;
    }

    TextView tv(String t, int sp, int color) {
        TextView x = new TextView(this);
        x.setText(t);
        x.setTextSize(sp);
        x.setTextColor(color);
        return x;
    }

    Button btn(String t, View.OnClickListener l) {
        Button x = new Button(this);
        x.setText(t);
        x.setAllCaps(false);
        x.setTextColor(0xFFFFFFFF);
        x.setBackground(panel(DEEP, CYAN));
        x.setOnClickListener(l);
        return x;
    }

    void add(LinearLayout parent, View v, int topDp) {
        LinearLayout.LayoutParams p = new LinearLayout.LayoutParams(MATCH, WRAP);
        p.topMargin = dp(topDp);
        parent.addView(v, p);
    }

    EditText field(String hint) {
        EditText e = new EditText(this);
        e.setHint(hint);
        e.setSingleLine(true);
        e.setTextColor(0xFFFFFFFF);
        e.setHintTextColor(0xFF6A7F99);
        return e;
    }

    @Override protected void onCreate(Bundle b) {
        super.onCreate(b);
        prefs = getSharedPreferences("jarvis", MODE_PRIVATE);
        langIdx = prefs.getInt("lang", 0);

        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        root.setBackgroundColor(BG);
        root.setPadding(dp(14), dp(10), dp(14), dp(10));

        LinearLayout top = new LinearLayout(this);
        top.setOrientation(LinearLayout.HORIZONTAL);
        top.setGravity(Gravity.CENTER_VERTICAL);
        TextView title = tv("J A R V I S", 18, CYAN);
        title.setTypeface(Typeface.MONOSPACE, Typeface.BOLD);
        top.addView(title, new LinearLayout.LayoutParams(0, WRAP, 1f));
        TextView gear = tv("⚙", 26, CYAN);
        gear.setPadding(dp(10), 0, dp(4), 0);
        gear.setOnClickListener(v -> settings.setVisibility(
                settings.getVisibility() == View.VISIBLE ? View.GONE : View.VISIBLE));
        top.addView(gear);
        root.addView(top, new LinearLayout.LayoutParams(MATCH, WRAP));

        settings = new LinearLayout(this);
        settings.setOrientation(LinearLayout.VERTICAL);
        settings.setPadding(dp(10), dp(6), dp(10), dp(10));
        settings.setBackground(panel(PANEL, EDGE));
        settings.setVisibility(View.GONE);
        keyBox = field("Gemini API Key");
        keyBox.setText(prefs.getString("key", ""));
        settings.addView(keyBox);
        ccBox = field("Country code (Pakistan 92, India 91)");
        ccBox.setInputType(InputType.TYPE_CLASS_NUMBER);
        ccBox.setText(prefs.getString("cc", "92"));
        settings.addView(ccBox);
        add(settings, btn("Save / محفوظ کریں", v -> {
            prefs.edit().putString("key", keyBox.getText().toString().trim())
                    .putString("cc", ccBox.getText().toString().trim()).apply();
            Toast.makeText(this, "Saved", Toast.LENGTH_SHORT).show();
            settings.setVisibility(View.GONE);
        }), 6);
        langBtn = btn("زبان: " + langNames[langIdx], v -> {
            langIdx = (langIdx + 1) % langCodes.length;
            prefs.edit().putInt("lang", langIdx).apply();
            langBtn.setText("زبان: " + langNames[langIdx]);
        });
        add(settings, langBtn, 6);
        add(settings, btn("Accessibility چالو کریں", v ->
                startActivity(new Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))), 6);
        add(settings, btn("🛑 ایمرجنسی بند اور حذف", v -> emergencyStop()), 6);
        add(root, settings, 6);

        LinearLayout stat = new LinearLayout(this);
        stat.setOrientation(LinearLayout.VERTICAL);
        stat.setPadding(dp(12), dp(6), dp(12), dp(6));
        stat.setBackground(panel(PANEL, EDGE));
        clockTv = tv("", 30, CYAN);
        clockTv.setTypeface(Typeface.MONOSPACE, Typeface.BOLD);
        clockTv.setGravity(Gravity.CENTER);
        statTv = tv("", 13, TXT);
        statTv.setTypeface(Typeface.MONOSPACE);
        statTv.setGravity(Gravity.CENTER);
        stat.addView(clockTv);
        stat.addView(statTv);
        add(root, stat, 8);

        reactor = new Reactor(this);
        root.addView(reactor, new LinearLayout.LayoutParams(MATCH, dp(170)));

        card = new LinearLayout(this);
        card.setOrientation(LinearLayout.HORIZONTAL);
        card.setPadding(dp(8), dp(8), dp(8), dp(8));
        card.setBackground(panel(PANEL, CYAN));
        card.setVisibility(View.GONE);
        cardImg = new ImageView(this);
        cardImg.setScaleType(ImageView.ScaleType.CENTER_CROP);
        card.addView(cardImg, new LinearLayout.LayoutParams(dp(96), dp(96)));
        ScrollView cs = new ScrollView(this);
        cardTxt = tv("", 15, 0xFFFFFFFF);
        cs.addView(cardTxt);
        LinearLayout.LayoutParams cp = new LinearLayout.LayoutParams(0, dp(130), 1f);
        cp.leftMargin = dp(8);
        card.addView(cs, cp);
        add(root, card, 4);

        log = tv("", 15, TXT);
        log.setPadding(dp(10), dp(8), dp(10), dp(8));
        scroll = new ScrollView(this);
        scroll.setBackground(panel(PANEL, EDGE));
        scroll.addView(log);
        LinearLayout.LayoutParams sp = new LinearLayout.LayoutParams(MATCH, 0, 1f);
        sp.topMargin = dp(8);
        root.addView(scroll, sp);

        micBtn = btn("🎤 بات شروع کریں", v -> toggleConversation());
        micBtn.setTextSize(20);
        LinearLayout.LayoutParams mp = new LinearLayout.LayoutParams(MATCH, dp(58));
        mp.topMargin = dp(8);
        root.addView(micBtn, mp);

        setContentView(root);

        requestPermissions(new String[]{
                Manifest.permission.RECORD_AUDIO,
                Manifest.permission.CALL_PHONE,
                Manifest.permission.READ_CONTACTS,
                Manifest.permission.ANSWER_PHONE_CALLS}, 1);

        tts = new TextToSpeech(this, this);
    }

    @Override public void onInit(int status) {
        ttsReady = status == TextToSpeech.SUCCESS;
        if (!ttsReady) return;
        tts.setOnUtteranceProgressListener(new UtteranceProgressListener() {
            @Override public void onStart(String id) { }
            @Override public void onDone(String id) {
                ui.post(() -> {
                    speaking = false;
                    reactor.setState(0);
                    if (conversation) startListening();
                });
            }
            @Override public void onError(String id) { onDone(id); }
        });
    }

    @Override protected void onResume() {
        super.onResume();
        resumed = true;
        ui.post(tick);
    }

    @Override protected void onPause() {
        super.onPause();
        resumed = false;
        ui.removeCallbacks(tick);
    }

    @Override protected void onDestroy() {
        super.onDestroy();
        if (recognizer != null) recognizer.destroy();
        if (tts != null) tts.shutdown();
    }

    void updateStatus() {
        Date now = new Date();
        clockTv.setText(sdf.format(now));
        Intent bi = registerReceiver(null, new IntentFilter(Intent.ACTION_BATTERY_CHANGED));
        int lvl = bi == null ? -1 : bi.getIntExtra(BatteryManager.EXTRA_LEVEL, -1);
        int sc = bi == null ? 100 : bi.getIntExtra(BatteryManager.EXTRA_SCALE, 100);
        int bat = lvl < 0 ? 0 : lvl * 100 / sc;
        ActivityManager am = (ActivityManager) getSystemService(Context.ACTIVITY_SERVICE);
        ActivityManager.MemoryInfo mi = new ActivityManager.MemoryInfo();
        am.getMemoryInfo(mi);
        int ram = (int) (100 - mi.availMem * 100 / mi.totalMem);
        statTv.setText(sdd.format(now) + "\nBAT " + bat + "%    RAM " + ram + "%");
    }

    void addLog(String s) {
        log.append(s + "\n\n");
        scroll.post(() -> scroll.fullScroll(View.FOCUS_DOWN));
    }

    // ---------- voice ----------

    void toggleConversation() {
        if (!conversation) {
            conversation = true;
            micBtn.setText("⏹ روکیں");
            startListening();
        } else {
            stopConversation();
        }
    }

    void stopConversation() {
        conversation = false;
        micBtn.setText("🎤 بات شروع کریں");
        if (recognizer != null) recognizer.cancel();
        if (tts != null) tts.stop();
        speaking = false;
        reactor.setState(0);
    }

    void startListening() {
        if (speaking || !conversation) return;
        reactor.setState(1);
        if (recognizer == null) {
            recognizer = SpeechRecognizer.createSpeechRecognizer(this);
            recognizer.setRecognitionListener(new RecognitionListener() {
                @Override public void onReadyForSpeech(Bundle p) { }
                @Override public void onBeginningOfSpeech() { }
                @Override public void onRmsChanged(float v) { }
                @Override public void onBufferReceived(byte[] bf) { }
                @Override public void onEndOfSpeech() { }
                @Override public void onPartialResults(Bundle p) { }
                @Override public void onEvent(int t, Bundle p) { }
                @Override public void onError(int err) {
                    if (!conversation) return;
                    if (err == SpeechRecognizer.ERROR_NO_MATCH
                            || err == SpeechRecognizer.ERROR_SPEECH_TIMEOUT
                            || err == SpeechRecognizer.ERROR_RECOGNIZER_BUSY) {
                        if (resumed) ui.postDelayed(() -> startListening(), 600);
                    } else {
                        addLog("مائک کی خرابی (کوڈ " + err + ")");
                        stopConversation();
                    }
                }
                @Override public void onResults(Bundle r) {
                    ArrayList<String> list = r.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
                    if (list != null && !list.isEmpty()) handle(list.get(0));
                    else if (conversation && resumed) startListening();
                }
            });
        }
        Intent i = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        i.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
        i.putExtra(RecognizerIntent.EXTRA_LANGUAGE, langCodes[langIdx]);
        recognizer.startListening(i);
    }

    void speak(String text) {
        if (!ttsReady || text == null || text.isEmpty()) {
            reactor.setState(0);
            if (conversation) startListening();
            return;
        }
        boolean urdu = text.matches("(?s).*[\\u0600-\\u06FF].*");
        Locale loc = urdu ? new Locale("ur", "PK") : Locale.US;
        int r = tts.setLanguage(loc);
        if (urdu && (r == TextToSpeech.LANG_MISSING_DATA || r == TextToSpeech.LANG_NOT_SUPPORTED)) {
            tts.setLanguage(new Locale("hi", "IN"));
        }
        speaking = true;
        reactor.setState(3);
        tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "u" + System.currentTimeMillis());
    }

    String shortText(String s) {
        if (s.length() <= 350) return s;
        int k = Math.max(s.lastIndexOf('۔', 350), s.lastIndexOf('.', 350));
        return k > 100 ? s.substring(0, k + 1) : s.substring(0, 350);
    }

    void handle(final String text) {
        addLog("آپ: " + text);
        if (prefs.getString("key", "").isEmpty()) {
            stopConversation();
            addLog("پہلے ⚙ میں Gemini Key لکھ کر Save دبائیں");
            return;
        }
        reactor.setState(2);
        new Thread(() -> {
            try {
                String raw = callGemini(text).trim();
                raw = raw.replace("```json", "").replace("```", "").trim();
                final JSONObject j = new JSONObject(raw);
                ui.post(() -> {
                    String say = j.optString("say");
                    String a = j.optString("action", "none");
                    addLog("جارویس: " + say);
                    if (a.equals("search_web")) {
                        runSearch(j.optString("text"), j.optString("target"));
                    } else {
                        speak(say);
                        act(a, j.optString("target"), j.optString("text"));
                    }
                });
            } catch (final Exception e) {
                ui.post(() -> {
                    addLog("خرابی: " + e.getMessage());
                    stopConversation();
                });
            }
        }).start();
    }

    // ---------- Gemini ----------

    JSONObject content(String role, String text) throws Exception {
        return new JSONObject().put("role", role).put("parts",
                new JSONArray().put(new JSONObject().put("text", text)));
    }

    String readAll(InputStream is) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(is, "UTF-8"));
        StringBuilder sb = new StringBuilder();
        String line;
        while ((line = br.readLine()) != null) sb.append(line);
        br.close();
        return sb.toString();
    }

    String gemini(JSONObject body) throws Exception {
        Exception last = null;
        for (String model : MODELS) {
            try {
                URL u = new URL("https://generativelanguage.googleapis.com/v1beta/models/" + model + ":generateContent");
                HttpURLConnection c = (HttpURLConnection) u.openConnection();
                c.setRequestMethod("POST");
                c.setConnectTimeout(10000);
                c.setReadTimeout(25000);
                c.setRequestProperty("Content-Type", "application/json");
                c.setRequestProperty("x-goog-api-key", prefs.getString("key", ""));
                c.setDoOutput(true);
                OutputStream os = c.getOutputStream();
                os.write(body.toString().getBytes("UTF-8"));
                os.close();
                int code = c.getResponseCode();
                InputStream is = code >= 200 && code < 300 ? c.getInputStream() : c.getErrorStream();
                String resp = readAll(is);
                if (code >= 200 && code < 300) return resp;
                last = new Exception("Gemini " + code + " (" + model + "): "
                        + (resp.length() > 160 ? resp.substring(0, 160) : resp));
                // wrong key or bad request: other models will fail too
                if (code == 401 || code == 403) throw last;
            } catch (java.io.IOException e) {
                last = new Exception("نیٹ ورک سست ہے یا سرور جواب نہیں دے رہا (" + model + ")");
            }
        }
        throw last;
    }

    String callGemini(String userText) throws Exception {
        history.put(content("user", userText));
        while (history.length() > 12) { history.remove(0); history.remove(0); }

        JSONObject body = new JSONObject();
        body.put("systemInstruction", new JSONObject().put("parts",
                new JSONArray().put(new JSONObject().put("text", SYSTEM))));
        body.put("contents", history);
        body.put("generationConfig", new JSONObject().put("responseMimeType", "application/json"));

        String out = new JSONObject(gemini(body))
                .getJSONArray("candidates").getJSONObject(0)
                .getJSONObject("content").getJSONArray("parts")
                .getJSONObject(0).getString("text");
        history.put(content("model", out));
        return out;
    }

    // returns {answer, sources}
    String[] geminiSearch(String question) throws Exception {
        JSONObject body = new JSONObject();
        body.put("systemInstruction", new JSONObject().put("parts", new JSONArray().put(new JSONObject().put("text",
                "Answer in the language of the question (Urdu in Urdu script, or English). "
              + "Use at most 4 short sentences, plain text, newest facts first, no markdown, no lists."))));
        body.put("contents", new JSONArray().put(content("user", question)));
        body.put("tools", new JSONArray().put(new JSONObject().put("google_search", new JSONObject())));

        JSONObject cand = new JSONObject(gemini(body)).getJSONArray("candidates").getJSONObject(0);
        JSONArray parts = cand.getJSONObject("content").getJSONArray("parts");
        StringBuilder ans = new StringBuilder();
        for (int i = 0; i < parts.length(); i++) ans.append(parts.getJSONObject(i).optString("text"));

        StringBuilder src = new StringBuilder();
        JSONObject gm = cand.optJSONObject("groundingMetadata");
        if (gm != null && gm.optJSONArray("groundingChunks") != null) {
            JSONArray ch = gm.getJSONArray("groundingChunks");
            int n = 0;
            for (int i = 0; i < ch.length() && n < 3; i++) {
                JSONObject w = ch.getJSONObject(i).optJSONObject("web");
                if (w != null && !w.optString("title").isEmpty()) {
                    src.append(n == 0 ? "ذرائع: " : " | ").append(w.optString("title"));
                    n++;
                }
            }
        }
        return new String[]{ans.toString().trim(), src.toString()};
    }

    void runSearch(final String q, final String subject) {
        reactor.setState(2);
        new Thread(() -> {
            try {
                final String[] r = geminiSearch(q);
                final Bitmap bmp = (subject == null || subject.isEmpty()) ? null : wikiImage(subject);
                ui.post(() -> {
                    showCard(bmp, r[0], r[1]);
                    speak(shortText(r[0]));
                });
            } catch (final Exception e) {
                ui.post(() -> {
                    addLog("خرابی: " + e.getMessage());
                    stopConversation();
                });
            }
        }).start();
    }

    void showCard(Bitmap bmp, String ans, String src) {
        card.setVisibility(View.VISIBLE);
        if (bmp != null) {
            cardImg.setImageBitmap(bmp);
            cardImg.setVisibility(View.VISIBLE);
        } else {
            cardImg.setVisibility(View.GONE);
        }
        cardTxt.setText(src.isEmpty() ? ans : ans + "\n\n" + src);
    }

    String httpGet(String url) throws Exception {
        HttpURLConnection c = (HttpURLConnection) new URL(url).openConnection();
        c.setConnectTimeout(10000);
        c.setReadTimeout(15000);
        c.setRequestProperty("User-Agent", "JarvisApp/1.0 (personal assistant)");
        return readAll(c.getInputStream());
    }

    Bitmap wikiImage(String q) {
        try {
            String u = "https://en.wikipedia.org/w/api.php?action=query&generator=search&gsrsearch="
                    + Uri.encode(q) + "&gsrlimit=4&prop=pageimages&piprop=thumbnail&pithumbsize=400&format=json";
            JSONObject pages = new JSONObject(httpGet(u)).getJSONObject("query").getJSONObject("pages");
            JSONObject best = null;
            int bi = 99;
            Iterator<String> it = pages.keys();
            while (it.hasNext()) {
                JSONObject pg = pages.getJSONObject(it.next());
                int idx = pg.optInt("index", 99);
                if (pg.has("thumbnail") && idx < bi) { bi = idx; best = pg; }
            }
            if (best == null) return null;
            String src = best.getJSONObject("thumbnail").getString("source");
            HttpURLConnection c = (HttpURLConnection) new URL(src).openConnection();
            c.setConnectTimeout(10000);
            c.setReadTimeout(15000);
            c.setRequestProperty("User-Agent", "JarvisApp/1.0 (personal assistant)");
            InputStream is = c.getInputStream();
            Bitmap bm = BitmapFactory.decodeStream(is);
            is.close();
            return bm;
        } catch (Exception e) {
            return null;
        }
    }

    // ---------- actions ----------

    void emergencyStop() {
        stopConversation();
        if (JarvisAccess.instance != null) JarvisAccess.instance.disableSelf();
        startActivity(new Intent(Intent.ACTION_DELETE, Uri.parse("package:" + getPackageName())));
    }

    void act(String a, String target, String text) {
        try {
            switch (a) {
                case "call": {
                    String num = resolve(target);
                    if (num == null) { addLog("نمبر نہیں ملا: " + target); return; }
                    startActivity(new Intent(Intent.ACTION_CALL, Uri.parse("tel:" + Uri.encode(num))));
                    break;
                }
                case "whatsapp": {
                    String num = resolve(target);
                    if (num == null) { addLog("نمبر نہیں ملا: " + target); return; }
                    num = fullNumber(num);
                    Intent i = new Intent(Intent.ACTION_VIEW,
                            Uri.parse("https://wa.me/" + num + "?text=" + Uri.encode(text)));
                    i.setPackage("com.whatsapp");
                    JarvisAccess.sendUntil = System.currentTimeMillis() + 20000;
                    startActivity(i);
                    break;
                }
                case "open_app":
                    if (!openApp(target)) addLog("ایپ نہیں ملی: " + target);
                    break;
                case "search_youtube": {
                    Intent i = new Intent(Intent.ACTION_SEARCH);
                    i.setPackage("com.google.android.youtube");
                    i.putExtra("query", text);
                    i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                    try { startActivity(i); }
                    catch (Exception e) {
                        startActivity(new Intent(Intent.ACTION_VIEW,
                                Uri.parse("https://www.youtube.com/results?search_query=" + Uri.encode(text))));
                    }
                    break;
                }
                case "answer_call": {
                    TelecomManager tm = (TelecomManager) getSystemService(Context.TELECOM_SERVICE);
                    tm.acceptRingingCall();
                    break;
                }
                case "scroll_down": case "scroll_up": case "back": case "home": case "click": {
                    JarvisAccess s = JarvisAccess.instance;
                    if (s == null) { addLog("پہلے Accessibility چالو کریں"); return; }
                    if (a.equals("scroll_down")) s.swipe(true);
                    else if (a.equals("scroll_up")) s.swipe(false);
                    else if (a.equals("back")) s.back();
                    else if (a.equals("home")) s.home();
                    else if (!s.clickText(target)) addLog("اسکرین پر نہیں ملا: " + target);
                    break;
                }
                default:
                    break;
            }
        } catch (Exception e) {
            addLog("عمل میں خرابی: " + e.getMessage());
        }
    }

    String resolve(String t) {
        if (t == null || t.trim().isEmpty()) return null;
        if (t.replaceAll("[0-9+\\s-]", "").isEmpty()) return t.replaceAll("[^0-9+]", "");
        if (checkSelfPermission(Manifest.permission.READ_CONTACTS) != PackageManager.PERMISSION_GRANTED) return null;
        Cursor c = getContentResolver().query(
                ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                new String[]{ContactsContract.CommonDataKinds.Phone.NUMBER},
                ContactsContract.CommonDataKinds.Phone.DISPLAY_NAME + " LIKE ?",
                new String[]{"%" + t.trim() + "%"}, null);
        try {
            if (c != null && c.moveToFirst()) return c.getString(0).replaceAll("[^0-9+]", "");
        } finally {
            if (c != null) c.close();
        }
        return null;
    }

    String fullNumber(String n) {
        if (n.startsWith("+")) return n.substring(1);
        if (n.startsWith("00")) return n.substring(2);
        if (n.startsWith("0")) return prefs.getString("cc", "92") + n.substring(1);
        return n;
    }

    boolean openApp(String name) {
        if (name == null || name.isEmpty()) return false;
        PackageManager pm = getPackageManager();
        Intent main = new Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER);
        List<ResolveInfo> apps = pm.queryIntentActivities(main, 0);
        String want = name.toLowerCase(Locale.ROOT).trim();
        for (ResolveInfo ri : apps) {
            String label = ri.loadLabel(pm).toString().toLowerCase(Locale.ROOT);
            if (label.equals(want) || label.contains(want) || want.contains(label)) {
                Intent i = pm.getLaunchIntentForPackage(ri.activityInfo.packageName);
                if (i != null) { startActivity(i); return true; }
            }
        }
        return false;
    }

    // ---------- arc reactor ----------

    static class Reactor extends View {
        final Paint p = new Paint(Paint.ANTI_ALIAS_FLAG);
        final DashPathEffect d1 = new DashPathEffect(new float[]{4f, 10f}, 0f);
        final DashPathEffect d2 = new DashPathEffect(new float[]{22f, 14f}, 0f);
        float angle = 0f;
        int state = 0; // 0 idle, 1 listening, 2 thinking, 3 speaking

        Reactor(Context c) { super(c); }

        void setState(int s) { state = s; }

        @Override protected void onDraw(Canvas c) {
            float cx = getWidth() / 2f, cy = getHeight() / 2f;
            float r = Math.min(getWidth(), getHeight()) / 2f - 6f;
            long t = SystemClock.uptimeMillis();
            double speed = state == 3 ? 110.0 : state == 1 ? 200.0 : 400.0;
            float k = 1f + (state == 0 ? 0.015f : 0.05f) * (float) Math.sin(t / speed);
            int col = state == 1 ? 0xFF6FE7FF : state == 2 ? 0xFFFFB347
                    : state == 3 ? 0xFFBDE8FF : 0xFF4FB3FF;

            p.setStyle(Paint.Style.STROKE);
            p.setColor(col);
            p.setAlpha(110);
            p.setStrokeWidth(2f);
            p.setPathEffect(d1);
            c.save();
            c.rotate(angle, cx, cy);
            c.drawCircle(cx, cy, r * k, p);
            c.restore();

            p.setColor(col);
            p.setStrokeWidth(10f);
            p.setPathEffect(d2);
            c.save();
            c.rotate(-angle * 1.5f, cx, cy);
            c.drawCircle(cx, cy, r * 0.78f * k, p);
            c.restore();

            p.setPathEffect(null);
            p.setStrokeWidth(5f);
            c.drawCircle(cx, cy, r * 0.58f, p);

            p.setStyle(Paint.Style.FILL);
            p.setColor(0xFF0F3A66);
            c.drawCircle(cx, cy, r * 0.4f, p);
            p.setColor(col);
            c.drawCircle(cx, cy, r * 0.2f * k, p);
            p.setColor(0xFF060B14);
            c.drawCircle(cx, cy, r * 0.07f, p);

            angle += state == 2 ? 3f : state == 0 ? 0.4f : 1.4f;
            postInvalidateOnAnimation();
        }
    }
}
