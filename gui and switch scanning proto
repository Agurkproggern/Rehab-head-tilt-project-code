import customtkinter as ctk
import smtplib
import threading
from email.message import EmailMessage
from datetime import datetime

# ── CONFIG ────────────────────────────────────────────────────────────────────
SENDER_EMAIL    = "testeremail133@gmail.com"
SENDER_PASSWORD = "hcmy idxf vroq smrh"
EMAIL_RECIPIENT = "323candrews@gmail.com"
CARER_GATEWAY   = "number@vtext.com"

# ── PALETTE ───────────────────────────────────────────────────────────────────
BG          = "#0b0d12"
BG2         = "#12151e"
BG3         = "#181c28"
BG4         = "#1e2235"
BORDER      = "#252b40"
BORDER2     = "#2e3550"
TEXT_DIM    = "#3d4560"
TEXT_MID    = "#7a84a8"
TEXT_BRIGHT = "#c8d0f0"
TEXT_WHITE  = "#eef0ff"
TEAL        = "#4ef0c0"
TEAL_DIM    = "#0a2e26"
TEAL_MID    = "#1a5c4a"
RED         = "#ff3d57"
RED_DIM     = "#2e0a10"
RED_MID     = "#5c1a24"
AMBER       = "#ffb020"
AMBER_DIM   = "#2e1e00"
BLUE        = "#4a9eff"
BLUE_DIM    = "#0a1e3c"

FONT = "Courier New"
APP_NAME    = "YourVoice AI"
APP_TAGLINE = "ADAPTIVE COMMUNICATION TOOL"

SYMPTOM_ICONS = {
    "BURNING":"fire","STABBING":"dagger","ACHING":"face","THROBBING":"heart",
    "SHOOTING":"bolt","PRESSURE":"box","TINGLING":"spark","CRAMPING":"swirl",
    "TENDER":"finger","NAUSEA":"sick",
}
AGGRAVATING_ICONS = {
    "MOVEMENT":"run","PRESSURE":"fist","HEAT":"therm","COLD":"snow",
    "EATING":"fork","BREATHING":"wind","STRESS":"angry","NOTHING":"x",
}
RELIEVING_ICONS = {
    "REST":"bed","MEDICATION":"pill","HEAT":"wave","COLD":"ice",
    "POSITION":"chair","DISTRACTION":"music","NOTHING":"x","UNSURE":"q",
}
IMPACT_ICONS = {
    "CAN WALK":"walk","REDUCED MOB.":"slow","CANNOT WALK":"stop",
    "CAN SPEAK":"speak","LIMITED SPEECH":"chat","CANNOT SPEAK":"mute",
    "CAN EAT":"eat","CANNOT EAT":"noeat","SLEEPING OK":"sleep","CANNOT SLEEP":"eye",
}
LOCATION_ICONS = {
    "HEAD":"head","NECK":"neck","CHEST":"chest","ABDOMEN":"belly",
    "BACK":"spine","SHOULDERS":"shld","ARMS":"arm","LEGS":"leg",
    "PELVIS":"pelv","MULTIPLE":"multi",
}

# Unicode symbols for tile icons
ICON_GLYPHS = {
    "fire":"🔥","dagger":"⚔","face":"😣","heart":"💓","bolt":"⚡","box":"⬜",
    "spark":"✦","swirl":"◎","finger":"☝","sick":"⊗",
    "run":"↯","fist":"⊕","therm":"⊙","snow":"❄","fork":"⊞","wind":"≋",
    "angry":"☒","x":"✕",
    "bed":"▭","pill":"⊡","wave":"≈","ice":"◈","chair":"⊟","music":"♫","q":"？",
    "walk":"↑","slow":"↗","stop":"⊘","speak":"◉","chat":"◑","mute":"◌",
    "eat":"⊕","noeat":"⊗","sleep":"◔","eye":"◉",
    "head":"◯","neck":"⊔","chest":"♡","belly":"○","spine":"⊣","shld":"⊢",
    "arm":"⌐","leg":"⌐","pelv":"△","multi":"⊞",
}

def get_icon(icon_dict, key):
    code = icon_dict.get(key, "x")
    return ICON_GLYPHS.get(code, "●")

def pain_color(n):
    if n <= 3:  return ("#2ecc87", "#082418")
    if n <= 6:  return (AMBER,     AMBER_DIM)
    return              (RED,       RED_DIM)

PAIN_DESCS = [
    ("No Pain",           "Feeling completely fine"),
    ("Barely Noticeable", "Almost no discomfort"),
    ("Minor Discomfort",  "Can be ignored with effort"),
    ("Noticeable",        "Distracting but manageable"),
    ("Moderate Pain",     "Interferes with daily tasks"),
    ("Moderately Strong", "Cannot be ignored for long"),
    ("Severe Pain",       "Interferes with basic activities"),
    ("Very Severe",       "Dominates all senses — alert fires"),
    ("Intense Pain",      "Physical activity impossible"),
    ("Excruciating",      "Barely able to communicate"),
    ("Worst Possible",    "Emergency — maximum alert"),
]

STEP_LABELS = {
    "greet":       ("·","START"),
    "emergency":   ("!","EMERGENCY"),
    "intensity":   ("1","INTENSITY"),
    "location":    ("2","LOCATION"),
    "description": ("3","DESCRIPTION"),
    "temporal":    ("4","TEMPORAL"),
    "influences":  ("5","INFLUENCES"),
    "functional":  ("6","IMPACT"),
    "report":      ("✓","REPORT"),
}

def make_label(parent, text, size=12, bold=False, color=TEXT_MID, **kw):
    weight = "bold" if bold else "normal"
    return ctk.CTkLabel(parent, text=text, font=(FONT, size, weight),
                        text_color=color, **kw)

def make_frame(parent, color=BG2, radius=10, **kw):
    return ctk.CTkFrame(parent, fg_color=color, corner_radius=radius, **kw)

# ══════════════════════════════════════════════════════════════════════════════
# INTERACTION MODEL
# ══════════════════════════════════════════════════════════════════════════════
# Two buttons: CONFIRM and UNDO.
#
# SINGLE-SELECT screens (greet, emergency, intensity, location, temporal):
#   CONFIRM → picks current tile, advances immediately
#   UNDO    → go back
#
# MULTI-SELECT screens (description, influences×2, functional):
#   CONFIRM → toggles current tile on/off, scan continues
#   UNDO    → clears all selections (if any), else go back
#   Advance → scanner reaches DONE tile, user presses CONFIRM
# ══════════════════════════════════════════════════════════════════════════════

class ScanMixin:
    def _scan_reset_all(self):
        for i, t in enumerate(self.tiles):
            if getattr(t, '_is_selected', False):
                continue  # keep selection styling
            is_done = getattr(t, '_is_done', False)
            if is_done:
                acc = t._accent
                t.configure(fg_color=getattr(t,'_bg_dim',BG3), border_color=acc, border_width=1)
                if hasattr(t,'_lbl'): t._lbl.configure(text_color=acc)
                if hasattr(t,'_sub'): t._sub.configure(text_color=acc)
            else:
                t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
                if hasattr(t,'_lbl'):     t._lbl.configure(text_color=TEXT_DIM)
                if hasattr(t,'_sub'):     t._sub.configure(text_color=TEXT_DIM)
                if hasattr(t,'_icon_lbl'):t._icon_lbl.configure(text_color=TEXT_DIM)

    def _scan_highlight(self, idx):
        t   = self.tiles[idx]
        acc = getattr(t, '_accent', TEAL)
        bg  = getattr(t, '_bg',     TEAL_DIM)
        if getattr(t, '_is_selected', False):
            t.configure(border_width=3)
        else:
            t.configure(fg_color=bg, border_color=acc, border_width=2)
            if hasattr(t,'_lbl'):     t._lbl.configure(text_color=acc)
            if hasattr(t,'_sub'):     t._sub.configure(text_color=acc)
            if hasattr(t,'_icon_lbl'):t._icon_lbl.configure(text_color=acc)

    def _scan_tick(self):
        if not self._active: return
        self._scan_reset_all()
        self._scan_highlight(self.scan_idx)
        self._on_scan_move(self.scan_idx)
        self.scan_idx = (self.scan_idx + 1) % len(self.tiles)
        self._after_id = self.root.after(self._scan_speed, self._scan_tick)

    def _on_scan_move(self, idx): pass

    def stop_scan(self):
        self._active = False
        if hasattr(self,'_after_id') and self._after_id:
            self.root.after_cancel(self._after_id)

    def get_current(self):
        return (self.scan_idx - 1) % len(self.tiles)


class BaseScreen(ScanMixin):
    def __init__(self, parent, root, app):
        self.parent      = parent
        self.root        = root
        self.app         = app
        self._active     = False
        self._after_id   = None
        self._scan_speed = 1000
        self.scan_idx    = 0
        self.tiles       = []
        self.frame       = make_frame(parent, color="transparent", radius=0)

    def show(self):
        self.frame.pack(fill="both", expand=True)
        self._active  = True
        self.scan_idx = 0
        self.on_show()

    def hide(self):
        self.stop_scan()
        self.frame.pack_forget()

    def on_show(self): pass
    def on_confirm(self): pass
    def on_undo(self): self.app.go_back()

    def destroy(self):
        self.stop_scan()
        self.frame.destroy()


# ── SCREEN 0: GREET ───────────────────────────────────────────────────────────
class GreetScreen(BaseScreen):
    def on_show(self):
        make_label(self.frame, APP_NAME, 42, bold=True, color=TEAL).pack(pady=(40,2))
        make_label(self.frame, APP_TAGLINE, 12, color=TEXT_MID).pack()
        make_label(self.frame, "─"*40, 10, color=BORDER2).pack(pady=16)
        make_label(self.frame, "Do you need immediate assistance?",
                   22, bold=True, color=TEXT_WHITE).pack(pady=(0,8))
        make_label(self.frame, "Scanning will highlight each choice — press CONFIRM when yours is lit",
                   11, color=TEXT_MID).pack(pady=(0,30))

        btn_row = make_frame(self.frame, color="transparent", radius=0)
        btn_row.pack()
        for label, sub, acc, bg in [
            ("YES","Emergency alert now",RED,RED_DIM),
            ("NO","Begin assessment",TEAL,TEAL_DIM),
        ]:
            t = make_frame(btn_row, color=BG3, radius=12,
                           border_width=1, border_color=BORDER, width=220, height=110)
            t.pack(side="left", padx=16)
            t.pack_propagate(False)
            t._accent = acc; t._bg = bg
            lbl = make_label(t, label, 32, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.38, anchor="center")
            sub_lbl = make_label(t, sub, 10, color=TEXT_DIM)
            sub_lbl.place(relx=0.5, rely=0.74, anchor="center")
            t._lbl = lbl; t._sub = sub_lbl
            self.tiles.append(t)
        self._scan_tick()

    def on_confirm(self):
        val = self.get_current()
        self.stop_scan()
        self.app.navigate_to("emergency" if val == 0 else "intensity")

    def on_undo(self): pass


# ── SCREEN 1: EMERGENCY ───────────────────────────────────────────────────────
class EmergencyScreen(BaseScreen):
    def __init__(self, *a, **kw):
        super().__init__(*a, **kw)
        self._phase = "verify"

    def on_show(self):
        self._phase = "verify"
        self._build_verify()

    def _build_verify(self):
        for w in self.frame.winfo_children(): w.destroy()
        self.tiles = []; self.scan_idx = 0; self._active = True

        make_label(self.frame, "⚠  EMERGENCY", 32, bold=True, color=RED).pack(pady=(40,8))
        make_label(self.frame, "Confirm you need immediate emergency assistance",
                   14, color=TEXT_MID).pack(pady=(0,30))

        row = make_frame(self.frame, color="transparent", radius=0)
        row.pack()
        for label, sub, acc, bg in [
            ("CONFIRM","Send alert now",RED,RED_DIM),
            ("CANCEL","Go back",TEAL,TEAL_DIM),
        ]:
            t = make_frame(row, color=BG3, radius=12,
                           border_width=1, border_color=BORDER, width=220, height=110)
            t.pack(side="left", padx=16)
            t.pack_propagate(False)
            t._accent = acc; t._bg = bg
            lbl = make_label(t, label, 24, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.38, anchor="center")
            s = make_label(t, sub, 10, color=TEXT_DIM)
            s.place(relx=0.5, rely=0.74, anchor="center")
            t._lbl = lbl; t._sub = s
            self.tiles.append(t)
        self._scan_tick()

    def on_confirm(self):
        if self._phase != "verify": return
        val = self.get_current()
        self.stop_scan()
        if val == 0:
            self._phase = "confirmed"
            self._show_sent()
            threading.Thread(target=self.app.send_emergency_alert, daemon=True).start()
        else:
            self.app.go_back()

    def _show_sent(self):
        for w in self.frame.winfo_children(): w.destroy()
        self.tiles = []
        make_label(self.frame, "⚠", 64, color=RED).pack(pady=(60,10))
        make_label(self.frame, "EMERGENCY ALERT SENT", 28, bold=True, color=RED).pack()
        make_label(self.frame, "Your carer has been notified.", 14, color=TEXT_MID).pack(pady=10)
        make_label(self.frame, "Press UNDO to return to main menu.", 11, color=TEXT_DIM).pack(pady=20)

    def on_undo(self): self.app.navigate_to("greet")


# ── SCREEN 2: INTENSITY ───────────────────────────────────────────────────────
class IntensityScreen(BaseScreen):
    def on_show(self):
        make_label(self.frame,"STEP 1 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"PAIN INTENSITY",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))
        make_label(self.frame,"Pain scale 0–10 · Mankoski scale",11,color=TEXT_MID).pack(pady=(0,4))
        make_label(self.frame,"Scanning highlights each level — CONFIRM when yours is lit",
                   11,color=TEXT_DIM).pack(pady=(0,8))

        row = make_frame(self.frame, color="transparent", radius=0)
        row.pack(fill="x", padx=40)
        make_label(row,"0 — NO PAIN",9,color=TEXT_DIM).pack(side="left")
        make_label(row,"10 — WORST PAIN",9,color=TEXT_DIM).pack(side="right")

        strip = make_frame(self.frame, color=BG2, radius=12, height=110)
        strip.pack(fill="x", padx=30, pady=6)
        strip.pack_propagate(False)
        inner = make_frame(strip, color="transparent", radius=0)
        inner.place(relx=0.5, rely=0.5, anchor="center")

        for i in range(11):
            acc, bg = pain_color(i)
            t = make_frame(inner, color=BG3, radius=8,
                           border_width=1, border_color=BORDER, width=70, height=82)
            t.pack(side="left", padx=3)
            t.pack_propagate(False)
            t._accent = acc; t._bg = bg
            n = make_label(t, str(i), 26, bold=True, color=TEXT_DIM)
            n.place(relx=0.5, rely=0.38, anchor="center")
            w = make_label(t,["NONE","MILD","MILD","MILD","MOD","MOD",
                               "MOD","SEV","SEV","SEV","WORST"][i],8,color=TEXT_DIM)
            w.place(relx=0.5, rely=0.76, anchor="center")
            t._lbl = n; t._sub = w
            self.tiles.append(t)

        self.prog = ctk.CTkProgressBar(self.frame, height=3,
                                       fg_color=BORDER, progress_color=TEAL)
        self.prog.pack(fill="x", padx=30, pady=(4,0))
        self.prog.set(0)

        self.desc_card = make_frame(self.frame, color=BG2, radius=10, height=58)
        self.desc_card.pack(fill="x", padx=30, pady=10)
        self.desc_card.pack_propagate(False)
        self.desc_main = make_label(self.desc_card,"",14,bold=True,color=TEXT_BRIGHT)
        self.desc_main.place(relx=0.5, rely=0.3, anchor="center")
        self.desc_sub  = make_label(self.desc_card,"",11,color=TEXT_MID)
        self.desc_sub.place(relx=0.5, rely=0.72, anchor="center")

        self._scan_tick()

    def _on_scan_move(self, idx):
        self.prog.set(idx/10)
        acc,_ = pain_color(idx)
        m,s   = PAIN_DESCS[idx]
        self.desc_main.configure(text=f"LEVEL {idx}  —  {m.upper()}", text_color=acc)
        self.desc_sub.configure(text=s)

    def on_confirm(self):
        val = self.get_current()
        self.stop_scan()
        self.app.report["intensity"]      = val
        self.app.report["intensity_desc"] = PAIN_DESCS[val][0]
        if val >= 7: self.app.report["alert_flag"] = True
        self.app.navigate_to("location")

    def on_undo(self): self.app.navigate_to("greet")


# ── SCREEN 3: LOCATION ────────────────────────────────────────────────────────
LOCATIONS = [
    ("HEAD","Skull, face, jaw"),("NECK","Throat, cervical"),
    ("CHEST","Ribs, sternum"),("ABDOMEN","Stomach, sides"),
    ("BACK","Spine, lumbar"),("SHOULDERS","Collar, rotator"),
    ("ARMS","Upper & lower"),("LEGS","Thighs to feet"),
    ("PELVIS","Hip, groin"),("MULTIPLE","More than one area"),
]

LOCATION_GLYPH = {
    "HEAD":"◯","NECK":"⊔","CHEST":"♡","ABDOMEN":"○","BACK":"⊣",
    "SHOULDERS":"⊢","ARMS":"⌐","LEGS":"╿","PELVIS":"△","MULTIPLE":"⊞",
}

class LocationScreen(BaseScreen):
    def on_show(self):
        make_label(self.frame,"STEP 2 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"PAIN LOCATION",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))
        make_label(self.frame,"Where is the pain occurring?",11,color=TEXT_MID).pack(pady=(0,4))
        make_label(self.frame,"Scanning highlights each area — CONFIRM when yours is lit",
                   11,color=TEXT_DIM).pack(pady=(0,12))

        grid_frame = make_frame(self.frame, color="transparent", radius=0)
        grid_frame.pack(padx=30)

        for i,(loc,sub) in enumerate(LOCATIONS):
            t = make_frame(grid_frame, color=BG3, radius=10,
                           border_width=1, border_color=BORDER, width=168, height=82)
            t.grid(row=i//5, column=i%5, padx=5, pady=5)
            t.pack_propagate(False)
            t._accent = BLUE; t._bg = BLUE_DIM

            glyph = LOCATION_GLYPH.get(loc,"●")
            icon_lbl = make_label(t, glyph, 20, bold=True, color=TEXT_DIM)
            icon_lbl.place(relx=0.5, rely=0.28, anchor="center")
            lbl = make_label(t, loc, 11, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.60, anchor="center")
            sub_lbl = make_label(t, sub, 8, color=TEXT_DIM)
            sub_lbl.place(relx=0.5, rely=0.82, anchor="center")
            t._lbl = lbl; t._sub = sub_lbl; t._icon_lbl = icon_lbl
            self.tiles.append(t)

        self._scan_tick()

    def on_confirm(self):
        val = self.get_current()
        self.stop_scan()
        self.app.report["location"]      = LOCATIONS[val][0]
        self.app.report["location_desc"] = LOCATIONS[val][1]
        self.app.navigate_to("description")


# ── SCREEN 4: DESCRIPTION (multi-select) ─────────────────────────────────────
SYMPTOMS = [
    ("BURNING","Hot, scorching"),("STABBING","Sharp, piercing"),
    ("ACHING","Deep, dull throb"),("THROBBING","Pulsing beat"),
    ("SHOOTING","Radiates outward"),("PRESSURE","Weight, squeezing"),
    ("TINGLING","Pins & needles"),("CRAMPING","Muscle spasm"),
    ("TENDER","Sore to touch"),("NAUSEA","With nausea"),
]
SYM_GLYPH = {
    "BURNING":"🔥","STABBING":"⚔","ACHING":"😣","THROBBING":"💗",
    "SHOOTING":"⚡","PRESSURE":"⬛","TINGLING":"✦","CRAMPING":"◎",
    "TENDER":"☝","NAUSEA":"⊗",
}

class DescriptionScreen(BaseScreen):
    def __init__(self, *a, **kw):
        super().__init__(*a, **kw)
        self.selected = set()

    def on_show(self):
        self.selected = set()
        make_label(self.frame,"STEP 3 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"PAIN DESCRIPTION",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))
        make_label(self.frame,"CONFIRM toggles each symptom · scan to DONE and CONFIRM to continue",
                   11,color=TEXT_MID).pack(pady=(0,6))

        self.sel_lbl = make_label(self.frame,"Selected: none",10,color=AMBER)
        self.sel_lbl.pack(pady=(0,8))

        grid_frame = make_frame(self.frame, color="transparent", radius=0)
        grid_frame.pack(padx=30)

        for i,(sym,sub) in enumerate(SYMPTOMS):
            t = make_frame(grid_frame, color=BG3, radius=10,
                           border_width=1, border_color=BORDER, width=168, height=84)
            t.grid(row=i//5, column=i%5, padx=5, pady=5)
            t.pack_propagate(False)
            t._accent = AMBER; t._bg = AMBER_DIM
            t._is_done = False; t._is_selected = False

            glyph = SYM_GLYPH.get(sym,"●")
            icon_lbl = make_label(t, glyph, 18, color=TEXT_DIM)
            icon_lbl.place(relx=0.5, rely=0.25, anchor="center")
            lbl = make_label(t, sym, 11, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.58, anchor="center")
            sub_lbl = make_label(t, sub, 8, color=TEXT_DIM)
            sub_lbl.place(relx=0.5, rely=0.80, anchor="center")
            t._lbl = lbl; t._sub = sub_lbl; t._icon_lbl = icon_lbl

            # Checkmark badge (top-right corner)
            ck_frame = make_frame(t, color=AMBER, radius=8, width=18, height=18)
            ck_frame.place(relx=0.94, rely=0.10, anchor="center")
            ck_lbl = ctk.CTkLabel(ck_frame, text="✓", font=(FONT,10,"bold"),
                                   text_color=BG, fg_color="transparent")
            ck_lbl.place(relx=0.5, rely=0.5, anchor="center")
            ck_frame.lower(); ck_frame.pack_propagate(False)
            t._check = ck_frame
            self.tiles.append(t)

        # DONE tile
        done = make_frame(grid_frame, color=TEAL_DIM, radius=10,
                          border_width=2, border_color=TEAL, width=168, height=84)
        done.grid(row=0, column=5, rowspan=2, padx=5, pady=5, sticky="ns")
        done.pack_propagate(False)
        done._accent = TEAL; done._bg = TEAL_MID; done._bg_dim = TEAL_DIM
        done._is_done = True; done._is_selected = False
        done_lbl = make_label(done,"DONE",20,bold=True,color=TEAL)
        done_lbl.place(relx=0.5, rely=0.38, anchor="center")
        done_sub = make_label(done,"continue →",9,color=TEAL)
        done_sub.place(relx=0.5, rely=0.70, anchor="center")
        done._lbl = done_lbl; done._sub = done_sub
        self.tiles.append(done)

        self._scan_tick()

    def _scan_reset_all(self):
        for i,t in enumerate(self.tiles):
            if getattr(t,'_is_done',False):
                t.configure(fg_color=TEAL_DIM, border_color=TEAL, border_width=1)
                t._lbl.configure(text_color=TEAL); t._sub.configure(text_color=TEAL)
            elif i in self.selected:
                pass  # keep selection
            else:
                t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
                t._lbl.configure(text_color=TEXT_DIM)
                t._sub.configure(text_color=TEXT_DIM)
                t._icon_lbl.configure(text_color=TEXT_DIM)

    def _select_tile(self, i):
        t = self.tiles[i]
        self.selected.add(i)
        t._is_selected = True
        t.configure(fg_color=AMBER_DIM, border_color=AMBER, border_width=2)
        t._lbl.configure(text_color=AMBER)
        t._sub.configure(text_color=AMBER)
        t._icon_lbl.configure(text_color=AMBER)
        t._check.lift()

    def _deselect_tile(self, i):
        t = self.tiles[i]
        self.selected.discard(i)
        t._is_selected = False
        t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
        t._lbl.configure(text_color=TEXT_DIM)
        t._sub.configure(text_color=TEXT_DIM)
        t._icon_lbl.configure(text_color=TEXT_DIM)
        t._check.lower()

    def on_confirm(self):
        val = self.get_current()
        t   = self.tiles[val]
        if t._is_done:
            syms = [SYMPTOMS[i][0] for i in sorted(self.selected)]
            self.app.report["symptoms"] = syms if syms else ["Unspecified"]
            self.stop_scan()
            self.app.navigate_to("temporal")
            return
        if val in self.selected: self._deselect_tile(val)
        else:                    self._select_tile(val)
        names = [SYMPTOMS[i][0] for i in sorted(self.selected)]
        self.sel_lbl.configure(
            text=f"Selected: {', '.join(names)}" if names else "Selected: none")

    def on_undo(self):
        if self.selected:
            for i in list(self.selected): self._deselect_tile(i)
            self.sel_lbl.configure(text="Selected: none")
        else:
            self.app.go_back()


# ── SCREEN 5: TEMPORAL ────────────────────────────────────────────────────────
ONSET_OPTIONS    = ["SUDDEN","GRADUAL","WOKE WITH IT","AFTER ACTIVITY"]
DURATION_OPTIONS = ["MINUTES","HOURS","DAYS","WEEKS","ONGOING"]

class TemporalScreen(BaseScreen):
    def __init__(self, *a, **kw):
        super().__init__(*a, **kw)
        self._phase = "onset"

    def on_show(self):
        self._phase = "onset"
        self._build_phase()

    def _build_phase(self):
        for w in self.frame.winfo_children(): w.destroy()
        self.tiles = []; self.scan_idx = 0; self._active = True

        make_label(self.frame,"STEP 4 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"TEMPORAL PATTERN",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))

        q = "How did the pain start?" if self._phase=="onset" else "How long have you had this pain?"
        make_label(self.frame, q, 13, color=TEXT_MID).pack(pady=(0,4))
        make_label(self.frame,"Scanning highlights each option — CONFIRM when yours is lit",
                   11,color=TEXT_DIM).pack(pady=(0,16))

        opts = ONSET_OPTIONS if self._phase=="onset" else DURATION_OPTIONS
        row  = make_frame(self.frame, color="transparent", radius=0)
        row.pack()
        for label in opts:
            t = make_frame(row, color=BG3, radius=10,
                           border_width=1, border_color=BORDER, width=190, height=72)
            t.pack(side="left", padx=8)
            t.pack_propagate(False)
            t._accent = TEAL; t._bg = TEAL_DIM
            lbl = make_label(t, label, 12, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.5, anchor="center")
            t._lbl = lbl
            self.tiles.append(t)
        self._scan_tick()

    def on_confirm(self):
        val = self.get_current()
        self.stop_scan()
        if self._phase=="onset":
            self.app.report["onset"] = ONSET_OPTIONS[val]
            self._phase = "duration"
            self._build_phase()
        else:
            self.app.report["duration"] = DURATION_OPTIONS[val]
            self.app.navigate_to("influences")


# ── SCREEN 6: INFLUENCES (multi-select, both phases) ─────────────────────────
AGGRAVATING  = ["MOVEMENT","PRESSURE","HEAT","COLD","EATING","BREATHING","STRESS","NOTHING"]
RELIEVING    = ["REST","MEDICATION","HEAT","COLD","POSITION","DISTRACTION","NOTHING","UNSURE"]

AGG_GLYPH = {
    "MOVEMENT":"↯","PRESSURE":"⊕","HEAT":"⊙","COLD":"❄",
    "EATING":"⊞","BREATHING":"≋","STRESS":"☒","NOTHING":"✕",
}
REL_GLYPH = {
    "REST":"▭","MEDICATION":"⊡","HEAT":"≈","COLD":"◈",
    "POSITION":"⊟","DISTRACTION":"♫","NOTHING":"✕","UNSURE":"？",
}

class InfluencesScreen(BaseScreen):
    def __init__(self, *a, **kw):
        super().__init__(*a, **kw)
        self._phase   = "agg"
        self.selected = set()

    def on_show(self):
        self._phase   = "agg"
        self.selected = set()
        self._build_phase()

    def _build_phase(self):
        for w in self.frame.winfo_children(): w.destroy()
        self.tiles = []; self.scan_idx = 0; self._active = True
        self.selected = set()

        make_label(self.frame,"STEP 5 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"PAIN INFLUENCES",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))

        if self._phase=="agg":
            make_label(self.frame,"What makes the pain WORSE?",13,color=RED).pack(pady=(0,4))
            opts=AGGRAVATING; acc=RED; bg=RED_DIM; gdict=AGG_GLYPH; ck_col=RED
        else:
            make_label(self.frame,"What makes the pain BETTER?",13,color=TEAL).pack(pady=(0,4))
            opts=RELIEVING; acc=TEAL; bg=TEAL_DIM; gdict=REL_GLYPH; ck_col=TEAL

        make_label(self.frame,
                   "CONFIRM toggles each factor · scan to DONE and CONFIRM to continue",
                   11,color=TEXT_DIM).pack(pady=(0,6))

        self.sel_lbl = make_label(self.frame,"Selected: none",10,color=acc)
        self.sel_lbl.pack(pady=(0,8))
        self._acc = acc; self._bg = bg; self._ck_col = ck_col

        grid = make_frame(self.frame, color="transparent", radius=0)
        grid.pack()

        for i,label in enumerate(opts):
            t = make_frame(grid, color=BG3, radius=10,
                           border_width=1, border_color=BORDER, width=168, height=84)
            t.grid(row=i//4, column=i%4, padx=5, pady=5)
            t.pack_propagate(False)
            t._accent = acc; t._bg = bg
            t._is_done = False; t._is_selected = False

            glyph = gdict.get(label,"●")
            icon_lbl = make_label(t, glyph, 20, bold=True, color=TEXT_DIM)
            icon_lbl.place(relx=0.5, rely=0.28, anchor="center")
            lbl = make_label(t, label, 11, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.65, anchor="center")
            t._lbl = lbl; t._icon_lbl = icon_lbl

            # Checkmark badge
            ck_frame = make_frame(t, color=ck_col, radius=8, width=18, height=18)
            ck_frame.place(relx=0.94, rely=0.10, anchor="center")
            ck_lbl2 = ctk.CTkLabel(ck_frame, text="✓", font=(FONT,10,"bold"),
                                    text_color=BG, fg_color="transparent")
            ck_lbl2.place(relx=0.5, rely=0.5, anchor="center")
            ck_frame.lower(); ck_frame.pack_propagate(False)
            t._check = ck_frame
            self.tiles.append(t)

        # DONE tile — col 4, spans 2 rows
        done_acc = RED if self._phase=="agg" else TEAL
        done_bg  = RED_DIM if self._phase=="agg" else TEAL_DIM
        done_mid = RED_MID if self._phase=="agg" else TEAL_MID
        done = make_frame(grid, color=done_bg, radius=10,
                          border_width=2, border_color=done_acc, width=168, height=84)
        done.grid(row=0, column=4, rowspan=2, padx=5, pady=5, sticky="ns")
        done.pack_propagate(False)
        done._accent = done_acc; done._bg = done_mid; done._bg_dim = done_bg
        done._is_done = True; done._is_selected = False
        done_lbl = make_label(done,"DONE",20,bold=True,color=done_acc)
        done_lbl.place(relx=0.5, rely=0.38, anchor="center")
        done_sub = make_label(done,"continue →",9,color=done_acc)
        done_sub.place(relx=0.5, rely=0.70, anchor="center")
        done._lbl = done_lbl; done._sub = done_sub
        self.tiles.append(done)

        self._scan_tick()

    def _scan_reset_all(self):
        for i,t in enumerate(self.tiles):
            if getattr(t,'_is_done',False):
                acc = t._accent
                t.configure(fg_color=t._bg_dim, border_color=acc, border_width=1)
                t._lbl.configure(text_color=acc); t._sub.configure(text_color=acc)
            elif i in self.selected:
                pass
            else:
                t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
                t._lbl.configure(text_color=TEXT_DIM)
                t._icon_lbl.configure(text_color=TEXT_DIM)

    def _select_tile(self, i):
        t = self.tiles[i]
        self.selected.add(i)
        t._is_selected = True
        t.configure(fg_color=t._bg, border_color=t._accent, border_width=2)
        t._lbl.configure(text_color=t._accent)
        t._icon_lbl.configure(text_color=t._accent)
        t._check.lift()

    def _deselect_tile(self, i):
        t = self.tiles[i]
        self.selected.discard(i)
        t._is_selected = False
        t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
        t._lbl.configure(text_color=TEXT_DIM)
        t._icon_lbl.configure(text_color=TEXT_DIM)
        t._check.lower()

    def on_confirm(self):
        val = self.get_current()
        t   = self.tiles[val]
        if t._is_done:
            self.stop_scan()
            opts  = AGGRAVATING if self._phase=="agg" else RELIEVING
            picks = [opts[i] for i in sorted(self.selected)] if self.selected else ["Nothing"]
            if self._phase=="agg":
                self.app.report["aggravating"] = ", ".join(picks)
                self._phase = "rel"
                self._build_phase()
            else:
                self.app.report["relieving"] = ", ".join(picks)
                self.app.navigate_to("functional")
            return
        if val in self.selected: self._deselect_tile(val)
        else:                    self._select_tile(val)
        opts  = AGGRAVATING if self._phase=="agg" else RELIEVING
        names = [opts[i] for i in sorted(self.selected)]
        self.sel_lbl.configure(
            text=f"Selected: {', '.join(names)}" if names else "Selected: none")

    def on_undo(self):
        if self.selected:
            for i in list(self.selected): self._deselect_tile(i)
            self.sel_lbl.configure(text="Selected: none")
        else:
            self.app.go_back()


# ── SCREEN 7: FUNCTIONAL IMPACT (multi-select) ────────────────────────────────
IMPACTS = [
    ("CAN WALK","Mobile, some pain"),("REDUCED MOB.","Slowed, cautious"),
    ("CANNOT WALK","Bed/chair bound"),("CAN SPEAK","Verbal OK"),
    ("LIMITED SPEECH","Short sentences"),("CANNOT SPEAK","Non-verbal only"),
    ("CAN EAT","Appetite affected"),("CANNOT EAT","Nausea / no food"),
    ("SLEEPING OK","Some disruption"),("CANNOT SLEEP","Pain prevents rest"),
]
IMP_GLYPH = {
    "CAN WALK":"↑","REDUCED MOB.":"↗","CANNOT WALK":"⊘",
    "CAN SPEAK":"◉","LIMITED SPEECH":"◑","CANNOT SPEAK":"◌",
    "CAN EAT":"⊕","CANNOT EAT":"⊗","SLEEPING OK":"◔","CANNOT SLEEP":"◉",
}

class FunctionalScreen(BaseScreen):
    def __init__(self, *a, **kw):
        super().__init__(*a, **kw)
        self.selected = set()

    def on_show(self):
        self.selected = set()
        make_label(self.frame,"STEP 6 OF 6",10,color=TEXT_DIM).pack(pady=(20,2))
        make_label(self.frame,"FUNCTIONAL IMPACT",22,bold=True,color=TEXT_WHITE).pack(pady=(0,4))
        make_label(self.frame,
                   "CONFIRM toggles each item · scan to DONE and CONFIRM to generate report",
                   11,color=TEXT_MID).pack(pady=(0,6))

        self.sel_lbl = make_label(self.frame,"Selected: none",10,color=BLUE)
        self.sel_lbl.pack(pady=(0,8))

        grid = make_frame(self.frame, color="transparent", radius=0)
        grid.pack(padx=30)

        for i,(label,sub) in enumerate(IMPACTS):
            t = make_frame(grid, color=BG3, radius=10,
                           border_width=1, border_color=BORDER, width=168, height=84)
            t.grid(row=i//5, column=i%5, padx=5, pady=5)
            t.pack_propagate(False)
            t._accent = BLUE; t._bg = BLUE_DIM
            t._is_done = False; t._is_selected = False

            glyph = IMP_GLYPH.get(label,"●")
            icon_lbl = make_label(t, glyph, 18, bold=True, color=TEXT_DIM)
            icon_lbl.place(relx=0.5, rely=0.26, anchor="center")
            lbl = make_label(t, label, 10, bold=True, color=TEXT_DIM)
            lbl.place(relx=0.5, rely=0.58, anchor="center")
            sub_lbl = make_label(t, sub, 8, color=TEXT_DIM)
            sub_lbl.place(relx=0.5, rely=0.80, anchor="center")
            t._lbl = lbl; t._sub = sub_lbl; t._icon_lbl = icon_lbl

            ck_frame = make_frame(t, color=BLUE, radius=8, width=18, height=18)
            ck_frame.place(relx=0.94, rely=0.10, anchor="center")
            ck_lbl3 = ctk.CTkLabel(ck_frame, text="✓", font=(FONT,10,"bold"),
                                    text_color=BG, fg_color="transparent")
            ck_lbl3.place(relx=0.5, rely=0.5, anchor="center")
            ck_frame.lower(); ck_frame.pack_propagate(False)
            t._check = ck_frame
            self.tiles.append(t)

        # DONE tile
        done = make_frame(grid, color=TEAL_DIM, radius=10,
                          border_width=2, border_color=TEAL, width=168, height=84)
        done.grid(row=0, column=5, rowspan=2, padx=5, pady=5, sticky="ns")
        done.pack_propagate(False)
        done._accent = TEAL; done._bg = TEAL_MID; done._bg_dim = TEAL_DIM
        done._is_done = True; done._is_selected = False
        done_lbl = make_label(done,"DONE",20,bold=True,color=TEAL)
        done_lbl.place(relx=0.5, rely=0.38, anchor="center")
        done_sub = make_label(done,"generate →",9,color=TEAL)
        done_sub.place(relx=0.5, rely=0.70, anchor="center")
        done._lbl = done_lbl; done._sub = done_sub
        self.tiles.append(done)

        self._scan_tick()

    def _scan_reset_all(self):
        for i,t in enumerate(self.tiles):
            if getattr(t,'_is_done',False):
                t.configure(fg_color=TEAL_DIM, border_color=TEAL, border_width=1)
                t._lbl.configure(text_color=TEAL); t._sub.configure(text_color=TEAL)
            elif i in self.selected:
                pass
            else:
                t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
                t._lbl.configure(text_color=TEXT_DIM)
                t._sub.configure(text_color=TEXT_DIM)
                t._icon_lbl.configure(text_color=TEXT_DIM)

    def _select_tile(self, i):
        t = self.tiles[i]
        self.selected.add(i)
        t._is_selected = True
        t.configure(fg_color=BLUE_DIM, border_color=BLUE, border_width=2)
        t._lbl.configure(text_color=BLUE)
        t._sub.configure(text_color=BLUE)
        t._icon_lbl.configure(text_color=BLUE)
        t._check.lift()

    def _deselect_tile(self, i):
        t = self.tiles[i]
        self.selected.discard(i)
        t._is_selected = False
        t.configure(fg_color=BG3, border_color=BORDER, border_width=1)
        t._lbl.configure(text_color=TEXT_DIM)
        t._sub.configure(text_color=TEXT_DIM)
        t._icon_lbl.configure(text_color=TEXT_DIM)
        t._check.lower()

    def on_confirm(self):
        val = self.get_current()
        t   = self.tiles[val]
        if t._is_done:
            impacts = [IMPACTS[i][0] for i in sorted(self.selected)]
            self.app.report["functional_impact"] = impacts if impacts else ["Unspecified"]
            self.stop_scan()
            self.app.navigate_to("report")
            return
        if val in self.selected: self._deselect_tile(val)
        else:                    self._select_tile(val)
        names = [IMPACTS[i][0] for i in sorted(self.selected)]
        self.sel_lbl.configure(
            text=f"Selected: {', '.join(names)}" if names else "Selected: none")

    def on_undo(self):
        if self.selected:
            for i in list(self.selected): self._deselect_tile(i)
            self.sel_lbl.configure(text="Selected: none")
        else:
            self.app.go_back()


# ── SCREEN 8: REPORT ─────────────────────────────────────────────────────────
class ReportScreen(BaseScreen):
    def on_show(self):
        r = self.app.report
        make_label(self.frame,"PAIN ASSESSMENT REPORT",20,bold=True,color=TEXT_WHITE).pack(pady=(24,4))
        make_label(self.frame,datetime.now().strftime("%d %b %Y  ·  %H:%M:%S"),
                   10,color=TEXT_DIM).pack(pady=(0,16))

        card = make_frame(self.frame, color=BG2, radius=12)
        card.pack(fill="x", padx=30, pady=(0,12))

        fields = [
            ("Intensity",f"{r.get('intensity','—')}/10  —  {r.get('intensity_desc','—')}",
             pain_color(r.get('intensity',0))[0]),
            ("Location",r.get("location","—"),BLUE),
            ("Symptoms",", ".join(r.get("symptoms",["—"])),AMBER),
            ("Onset",r.get("onset","—"),TEAL),
            ("Duration",r.get("duration","—"),TEAL),
            ("Aggravated by",r.get("aggravating","—"),RED),
            ("Relieved by",r.get("relieving","—"),TEAL),
            ("Impact",", ".join(r.get("functional_impact",["—"])),BLUE),
        ]
        for label,value,acc in fields:
            row = make_frame(card, color="transparent", radius=0, height=36)
            row.pack(fill="x", padx=20, pady=2)
            row.pack_propagate(False)
            make_label(row,f"{label:<16}",11,color=TEXT_DIM).place(x=0,rely=0.5,anchor="w")
            make_label(row,value,11,bold=True,color=acc).place(x=130,rely=0.5,anchor="w")

        alert = r.get("alert_flag",False)
        btn_row = make_frame(self.frame, color="transparent", radius=0)
        btn_row.pack(pady=10)

        ctk.CTkButton(btn_row, text="  SEND REPORT TO CARER",
            font=(FONT,14,"bold"),
            fg_color=RED_DIM if alert else TEAL_DIM,
            hover_color=RED_MID if alert else TEAL_MID,
            text_color=RED if alert else TEAL,
            border_width=1, border_color=RED if alert else TEAL,
            corner_radius=8, height=52, width=320,
            command=lambda: self._send(r)
        ).pack(side="left", padx=8)

        ctk.CTkButton(btn_row, text="  NEW ASSESSMENT",
            font=(FONT,13), fg_color=BG3, hover_color=BG4,
            text_color=TEXT_MID, border_width=1, border_color=BORDER,
            corner_radius=8, height=52, width=220,
            command=self.app.reset
        ).pack(side="left", padx=8)

        self.status_lbl = make_label(self.frame,"",11,color=TEXT_MID)
        self.status_lbl.pack(pady=6)
        if alert:
            make_label(self.frame,"⚠  Pain level ≥ 7 — carer alert will be included",
                       11,color=RED).pack(pady=4)

    def _send(self, r):
        self.status_lbl.configure(text="Sending…", text_color=TEXT_MID)
        threading.Thread(target=self.app.send_report, args=(r,), daemon=True).start()

    def on_confirm(self): pass
    def on_undo(self): self.app.navigate_to("functional")


# ── APP ───────────────────────────────────────────────────────────────────────
class ACTApp:
    def __init__(self, root):
        self.root = root
        self.root.title(f"{APP_NAME} Health Monitor")
        self.root.geometry("1100x800")
        self.root.minsize(960,700)
        self.root.configure(fg_color=BG)
        self.report = {}; self._history = []
        self._current_key = None; self._screens = {}
        self._build_chrome()
        self._build_screens()
        self.navigate_to("greet")

    def _build_chrome(self):
        bar = make_frame(self.root, color=BG2, radius=0, height=56)
        bar.pack(fill="x"); bar.pack_propagate(False)
        make_label(bar, APP_NAME, 22, bold=True, color=TEAL).place(x=24,y=10)
        make_label(bar, APP_TAGLINE, 8, color=TEXT_DIM).place(x=26,y=36)
        self._clock = make_label(bar,"",11,color=TEXT_DIM)
        self._clock.place(relx=1.0, x=-24, rely=0.5, anchor="e")
        self._tick_clock()

        self._rail = make_frame(self.root, color=BG3, radius=0, height=44)
        self._rail.pack(fill="x"); self._rail.pack_propagate(False)
        self._rail_labels = {}; self._build_rail()

        self._banner = make_frame(self.root, color=BG3, radius=0, height=40)
        self._banner.pack(fill="x"); self._banner.pack_propagate(False)
        self._banner_lbl = make_label(self._banner,
            "●  SCANNING — WAIT FOR YOUR ITEM, THEN PRESS CONFIRM", 11, color=TEAL)
        self._banner_lbl.place(relx=0.5, rely=0.5, anchor="center")

        self._body = make_frame(self.root, color="transparent", radius=0)
        self._body.pack(fill="both", expand=True)

        ctrl = make_frame(self.root, color=BG2, radius=0, height=68)
        ctrl.pack(fill="x", side="bottom"); ctrl.pack_propagate(False)

        self._undo_btn = ctk.CTkButton(ctrl, text="↩  UNDO",
            font=(FONT,13), fg_color=BG3, hover_color=BG4,
            text_color=TEXT_MID, border_width=1, border_color=BORDER,
            corner_radius=8, height=46, width=180, command=self._on_undo)
        self._undo_btn.place(relx=0.5, rely=0.5, anchor="center", x=-220)

        self._confirm_btn = ctk.CTkButton(ctrl, text="■  CONFIRM",
            font=(FONT,16,"bold"), fg_color=TEAL_DIM, hover_color=TEAL_MID,
            text_color=TEAL, border_width=1, border_color=TEAL,
            corner_radius=8, height=46, width=300, command=self._on_confirm)
        self._confirm_btn.place(relx=0.5, rely=0.5, anchor="center", x=80)

    def _build_rail(self):
        visible=["intensity","location","description","temporal","influences","functional","report"]
        for i,key in enumerate(visible):
            num,name = STEP_LABELS[key]
            col = make_frame(self._rail, color="transparent", radius=0)
            col.place(x=30+i*148, rely=0.5, anchor="w")
            dot = make_label(col,num,11,bold=True,color=TEXT_DIM)
            dot.pack(side="left",padx=(0,4))
            lbl = make_label(col,name,9,color=TEXT_DIM)
            lbl.pack(side="left")
            self._rail_labels[key]=(dot,lbl)

    def _update_rail(self, current_key):
        visible=["intensity","location","description","temporal","influences","functional","report"]
        order=["greet","emergency"]+visible
        try: cur_pos=order.index(current_key)
        except ValueError: cur_pos=0
        for key in visible:
            dot,lbl=self._rail_labels[key]
            pos=order.index(key)
            if   pos < cur_pos: dot.configure(text_color=TEAL);       lbl.configure(text_color=TEAL)
            elif pos==cur_pos:  dot.configure(text_color=TEXT_WHITE);  lbl.configure(text_color=TEXT_WHITE)
            else:               dot.configure(text_color=TEXT_DIM);    lbl.configure(text_color=TEXT_DIM)

    def _tick_clock(self):
        self._clock.configure(text=datetime.now().strftime("%d %b %Y   %H:%M:%S"))
        self.root.after(1000,self._tick_clock)

    def _build_screens(self):
        self._screens={
            "greet":GreetScreen(self._body,self.root,self),
            "emergency":EmergencyScreen(self._body,self.root,self),
            "intensity":IntensityScreen(self._body,self.root,self),
            "location":LocationScreen(self._body,self.root,self),
            "description":DescriptionScreen(self._body,self.root,self),
            "temporal":TemporalScreen(self._body,self.root,self),
            "influences":InfluencesScreen(self._body,self.root,self),
            "functional":FunctionalScreen(self._body,self.root,self),
            "report":ReportScreen(self._body,self.root,self),
        }

    def navigate_to(self, key):
        if self._current_key and self._current_key in self._screens:
            self._screens[self._current_key].hide()
        if self._current_key:
            self._history.append(self._current_key)
        self._current_key=key
        self._screens[key].show()
        self._update_rail(key)
        if key=="greet":
            self._set_banner("●  SCANNING — WAIT FOR YOUR CHOICE, THEN PRESS CONFIRM",TEAL,BG3)
        elif key=="emergency":
            self._set_banner("⚠  EMERGENCY — CONFIRM to send alert · UNDO to cancel",RED,RED_DIM)
        elif key=="report":
            self._set_banner("✓  ASSESSMENT COMPLETE — REVIEW AND SEND",TEAL,TEAL_DIM)
        else:
            step=STEP_LABELS.get(key,("",""))[1]
            self._set_banner(f"●  {step} — CONFIRM to select/toggle · UNDO to clear or go back",TEAL,BG3)

    def go_back(self):
        if self._history:
            prev=self._history.pop()
            if self._current_key in self._screens:
                self._screens[self._current_key].hide()
            self._current_key=prev
            self._screens[prev].show()
            self._update_rail(prev)
        else:
            self.navigate_to("greet")

    def reset(self):
        self.report={}; self._history=[]
        for s in self._screens.values(): s.destroy()
        self._screens={}; self._build_screens()
        self.navigate_to("greet")

    def _set_banner(self,text,color,bg):
        self._banner.configure(fg_color=bg)
        self._banner_lbl.configure(text=text,text_color=color)

    def _on_confirm(self):
        if self._current_key in self._screens:
            self._screens[self._current_key].on_confirm()

    def _on_undo(self):
        if self._current_key in self._screens:
            self._screens[self._current_key].on_undo()

    def send_emergency_alert(self):
        ts=datetime.now().strftime("%d %b %Y  %H:%M:%S")
        body=(f"{APP_NAME} EMERGENCY ALERT\n{'─'*32}\n"
              f"User requires IMMEDIATE assistance.\nTime: {ts}\n\nPlease respond immediately.")
        self._send_email("URGENT: Immediate Assistance Required",body)

    def send_report(self,r):
        ts=datetime.now().strftime("%d %b %Y  %H:%M:%S")
        alert="⚠ HIGH PAIN ALERT\n" if r.get("alert_flag") else ""
        syms=", ".join(r.get("symptoms",["—"]))
        imps=", ".join(r.get("functional_impact",["—"]))
        body=(f"{alert}{APP_NAME} PAIN ASSESSMENT REPORT\n{'─'*32}\n"
              f"Time        : {ts}\n"
              f"Intensity   : {r.get('intensity','—')}/10  —  {r.get('intensity_desc','—')}\n"
              f"Location    : {r.get('location','—')}\n"
              f"Symptoms    : {syms}\n"
              f"Onset       : {r.get('onset','—')}\n"
              f"Duration    : {r.get('duration','—')}\n"
              f"Aggravated  : {r.get('aggravating','—')}\n"
              f"Relieved    : {r.get('relieving','—')}\n"
              f"Impact      : {imps}\n")
        subj=(f"{'URGENT: ' if r.get('alert_flag') else ''}"
              f"Pain Report — Level {r.get('intensity','?')}/10")
        ok,err=self._send_email(subj,body)
        if ok: self.root.after(0,self._on_report_sent)
        else:  self.root.after(0,self._on_report_failed,err)

    def _send_email(self,subject,body):
        msg=EmailMessage()
        msg.set_content(body)
        msg["Subject"]=subject
        msg["From"]=SENDER_EMAIL
        msg["To"]=EMAIL_RECIPIENT
        try:
            with smtplib.SMTP_SSL("smtp.gmail.com",465) as smtp:
                smtp.login(SENDER_EMAIL,SENDER_PASSWORD)
                smtp.send_message(msg,from_addr=SENDER_EMAIL,
                                  to_addrs=[EMAIL_RECIPIENT,CARER_GATEWAY])
            return True,None
        except Exception as e:
            return False,str(e)

    def _on_report_sent(self):
        if self._current_key=="report":
            self._screens["report"].status_lbl.configure(
                text="✓  Report sent successfully.",text_color=TEAL)
        self._set_banner("✓  REPORT DELIVERED TO CARER",TEAL,TEAL_DIM)

    def _on_report_failed(self,err):
        if self._current_key=="report":
            self._screens["report"].status_lbl.configure(
                text=f"✗  Send failed: {err}",text_color=RED)


if __name__=="__main__":
    ctk.set_appearance_mode("dark")
    ctk.set_default_color_theme("dark-blue")
    root=ctk.CTk()
    app=ACTApp(root)
    root.mainloop()
