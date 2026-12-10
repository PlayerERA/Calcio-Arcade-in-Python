#pygame
#orientation: landscape
import io
import math
import os
import random
import struct
import wave
import pygame

os.environ.setdefault("SDL_HINT_ORIENTATIONS", "LandscapeLeft LandscapeRight")

try:
    import pygame._sdl2.controller
except Exception:
    pass

pygame.init()
try:
    pygame.mixer.init(frequency=22050, size=-16, channels=1, buffer=512)
    AUDIO_DISPONIBILE = True
except pygame.error:
    AUDIO_DISPONIBILE = False

screen = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)
WIDTH, HEIGHT = screen.get_size()
if WIDTH == 0 or HEIGHT == 0:
    WIDTH, HEIGHT = 1280, 720
    screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.FULLSCREEN)
elif HEIGHT > WIDTH:
    WIDTH, HEIGHT = HEIGHT, WIDTH
    screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.FULLSCREEN)

clock = pygame.time.Clock()

VERDE_CAMPO = (34, 139, 34)
VERDE_SCURO = (28, 115, 28)
BIANCO = (255, 255, 255)
NERO = (20, 20, 20)
GRIGIO_TRASP = (220, 220, 220)
GIALLO_ORO = (255, 215, 0)
VERDE_BTN = (40, 200, 90)
CIANO_BTN = (0, 190, 230)
ARANCIO_BTN = (230, 140, 30)
SQUADRE_REALI = {
    "INTER": ((14, 65, 168), (15, 20, 30), ["Sommer", "Pavard", "Acerbi", "Bastoni", "Dimarco", "Barella", "Calhanoglu", "Mkhitaryan", "Dumfries", "Lautaro", "Thuram"]),
    "MILAN": ((205, 28, 36), (22, 22, 22), ["Maignan", "Emerson", "Tomori", "Gabbia", "Theo", "Fofana", "Reijnders", "Pulisic", "Loftus", "Leao", "Morata"]),
    "JUVENTUS": ((235, 235, 240), (18, 18, 18), ["Di Gregorio", "Kalulu", "Bremer", "Gatti", "Cambiaso", "Locatelli", "Thuram K.", "Koopmeiners", "Conceicao", "Yildiz", "Vlahovic"]),
    "NAPOLI": ((24, 135, 225), (12, 55, 120), ["Meret", "Di Lorenzo", "Rrahmani", "Buongiorno", "Olivera", "Anguissa", "Lobotka", "McTominay", "Politano", "Kvara", "Lukaku"]),
    "ROMA": ((145, 24, 42), (235, 165, 25), ["Svilar", "Mancini", "Ndicka", "Hermoso", "Celik", "Cristante", "Pellegrini", "Angelino", "Soule", "Dybala", "Dovbyk"]),
    "ATALANTA": ((18, 55, 135), (20, 20, 20), ["Carnesecchi", "Djimsiti", "Hien", "Kolasinac", "Bellanova", "De Roon", "Ederson", "Zappacosta", "De Ketelaere", "Lookman", "Retegui"]),
    "PALERMO": ((235, 45, 135), (20, 125, 215), ["Desplanches", "Diakite", "Nedelcearu", "Nikolaou", "Lund", "Gomes", "Segre", "Ranocchia", "Insigne", "Brunori", "Henry"]),
    "BARI": ((225, 230, 235), (210, 30, 35), ["Radunovic", "Pucino", "Vicari", "Mantovani", "Dorval", "Benali", "Maita", "Lella", "Sibilli", "Lasagna", "Novakovich"]),
    "PARMA": ((245, 205, 25), (20, 65, 155), ["Suzuki", "Delprato", "Balogh", "Circati", "Valeri", "Bernabe", "Estevez", "Sohm", "Man", "Bonny", "Mihaila"]),
    "REAL MADRID": ((245, 245, 250), (212, 175, 55), ["Courtois", "Carvajal", "Militao", "Rudiger", "Mendy", "Valverde", "Tchouameni", "Modric", "Bellingham", "Vinicius", "Mbappe"]),
    "BARCELLONA": ((165, 18, 55), (18, 48, 125), ["Ter Stegen", "Kounde", "Cubarsi", "Araujo", "Balde", "Casado", "Pedri", "Olmo", "Yamal", "Raphinha", "Lewandowski"]),
    "ATLETICO MADRID": ((215, 28, 38), (240, 240, 245), ["Oblak", "Llorente", "Gimenez", "Le Normand", "Reinildo", "De Paul", "Koke", "Barrios", "Griezmann", "Julian", "Sorloth"]),
}

LISTA_SQUADRE = list(SQUADRE_REALI.keys())

FORMAZIONI = {
    "4-4-2": [(0.04, 0.50, "GK"), (0.22, 0.16, "DF"), (0.20, 0.39, "DF"), (0.20, 0.61, "DF"), (0.22, 0.84, "DF"), (0.46, 0.15, "MF"), (0.43, 0.38, "MF"), (0.43, 0.62, "MF"), (0.46, 0.85, "MF"), (0.72, 0.35, "FW"), (0.72, 0.65, "FW")],
    "4-3-3": [(0.04, 0.50, "GK"), (0.22, 0.16, "DF"), (0.20, 0.39, "DF"), (0.20, 0.61, "DF"), (0.22, 0.84, "DF"), (0.45, 0.25, "MF"), (0.42, 0.50, "MF"), (0.45, 0.75, "MF"), (0.70, 0.18, "FW"), (0.74, 0.50, "FW"), (0.70, 0.82, "FW")],
    "3-5-2": [(0.04, 0.50, "GK"), (0.20, 0.26, "DF"), (0.19, 0.50, "DF"), (0.20, 0.74, "DF"), (0.48, 0.12, "MF"), (0.42, 0.31, "MF"), (0.40, 0.50, "MF"), (0.42, 0.69, "MF"), (0.48, 0.88, "MF"), (0.72, 0.36, "FW"), (0.72, 0.64, "FW")],
    "5-3-2": [(0.04, 0.50, "GK"), (0.24, 0.12, "DF"), (0.20, 0.31, "DF"), (0.19, 0.50, "DF"), (0.20, 0.69, "DF"), (0.24, 0.88, "DF"), (0.46, 0.26, "MF"), (0.44, 0.50, "MF"), (0.46, 0.74, "MF"), (0.72, 0.36, "FW"), (0.72, 0.64, "FW")],
    "4-2-3-1": [(0.04, 0.50, "GK"), (0.22, 0.15, "DF"), (0.20, 0.38, "DF"), (0.20, 0.62, "DF"), (0.22, 0.85, "DF"), (0.38, 0.36, "MF"), (0.38, 0.64, "MF"), (0.56, 0.18, "MF"), (0.58, 0.50, "MF"), (0.56, 0.82, "MF"), (0.76, 0.50, "FW")],
    "3-4-3": [(0.04, 0.50, "GK"), (0.20, 0.25, "DF"), (0.19, 0.50, "DF"), (0.20, 0.75, "DF"), (0.46, 0.14, "MF"), (0.43, 0.38, "MF"), (0.43, 0.62, "MF"), (0.46, 0.86, "MF"), (0.71, 0.20, "FW"), (0.75, 0.50, "FW"), (0.71, 0.80, "FW")],
}
LISTA_FORMAZIONI = list(FORMAZIONI.keys())
DURATE_DISPONIBILI = [60, 90, 120]

def crea_suono_fischio():
    if not AUDIO_DISPONIBILE:
        return None
    sample_rate = 22050
    durata = 0.36
    n_samples = int(sample_rate * durata)
    buf = io.BytesIO()
    with wave.open(buf, "wb") as wf:
        wf.setnchannels(1)
        wf.setsampwidth(2)
        wf.setframerate(sample_rate)
        frames = bytearray()
        for i in range(n_samples):
            t = i / sample_rate
            trillo = 1.0 + 0.08 * math.sin(2 * math.pi * 48 * t)
            freq = 2750.0 * trillo
            inviluppo = min(1.0, t / 0.02) * min(1.0, (durata - t) / 0.04)
            val = int(14000 * inviluppo * math.sin(2 * math.pi * freq * t))
            frames.extend(struct.pack("<h", max(-32767, min(32767, val))))
        wf.writeframes(bytes(frames))
    buf.seek(0)
    return pygame.mixer.Sound(buf)

def crea_suono_tifo():
    if not AUDIO_DISPONIBILE:
        return None
    sample_rate = 22050
    durata = 1.35
    n_samples = int(sample_rate * durata)
    rng = random.Random(42)
    buf = io.BytesIO()
    with wave.open(buf, "wb") as wf:
        wf.setnchannels(1)
        wf.setsampwidth(2)
        wf.setframerate(sample_rate)
        frames = bytearray()
        prev = 0.0
        for i in range(n_samples):
            t = i / sample_rate
            rumore = rng.uniform(-1.0, 1.0)
            prev = 0.85 * prev + 0.15 * rumore
            onda = 0.65 + 0.35 * math.sin(2 * math.pi * 3.5 * t)
            inviluppo = min(1.0, t / 0.15) * ((1.0 - t / durata) ** 0.8)
            val = int(13500 * inviluppo * onda * prev)
            frames.extend(struct.pack("<h", max(-32767, min(32767, val))))
        wf.writeframes(bytes(frames))
    buf.seek(0)
    return pygame.mixer.Sound(buf)

suono_fischio = crea_suono_fischio()
suono_tifo = crea_suono_tifo()
haptic_device = None

try:
    pygame._sdl2.controller.init()
    if pygame._sdl2.controller.get_count() > 0:
        ctrl = pygame._sdl2.controller.Controller(0)
        ctrl.init()
        haptic_device = ctrl
except Exception:
    haptic_device = None

def riproduci_suono(suono):
    if audio_attivo and suono is not None:
        try:
            suono.play()
        except pygame.error:
            pass

def vibra_dispositivo(intensita=0.75, durata_ms=220):
    if not vibrazione_attiva:
        return
    if haptic_device is not None:
        try:
            haptic_device.rumble(intensita, intensita, durata_ms)
            return
        except Exception:
            pass
    try:
        if hasattr(pygame, "haptic") and pygame.haptic.get_count() > 0:
            h = pygame.haptic.Haptic(0)
            h.init()
            h.rumble(intensita, durata_ms)
            return
    except Exception:
        pass
    try:
        from plyer import vibrator
        vibrator.vibrate(time=durata_ms / 1000.0)
    except Exception:
        pass
gol_casa = 0
gol_ospiti = 0
partita_avviata = False
partita_finita = False
gioco_in_pausa = False
menu_aperto = False
grafica_alta = True

fuorigioco_attivo = True
falli_attivi = True
audio_attivo = True
vibrazione_attiva = True
mostra_pulsanti_touch = True

squadra_casa_id = "INTER"
squadra_ospiti_id = "MILAN"
nome_casa = squadra_casa_id
nome_ospiti = squadra_ospiti_id
nomi_casa = list(SQUADRE_REALI[squadra_casa_id][2])
nomi_ospiti = list(SQUADRE_REALI[squadra_ospiti_id][2])

modulo_casa = "4-4-2"
modulo_ospiti = "4-3-3"
squadra_controllata = "casa"
durata_partita = 90
tempo_rimanente = float(durata_partita)
scala_comandi = 1.0

scroll_menu = 0
modalita_editing = None
indice_giocatore_edit = 0
testo_editing = ""
avviso_arbitro = ""
avviso_timer = 0.0
ultimo_passaggio = None
cooldown_fallo = 0.0

azione_buffer = None
buffer_timer = 0.0

font_score = None
font_timer = None
font_btn = None
font_start = None
font_menu = None
font_nome = None
font_titolo = None

btn_start_rect = pygame.Rect(0, 0, 300, 80)
btn_gear_rect = pygame.Rect(0, 0, 140, 40)
btn_pause_rect = pygame.Rect(0, 0, 140, 40)
btn_resume_rect = pygame.Rect(0, 0, 280, 74)
menu_box = pygame.Rect(0, 0, 520, 460)
btn_scroll_up = pygame.Rect(0, 0, 54, 34)
btn_scroll_down = pygame.Rect(0, 0, 54, 34)

NUM_VOCI_MENU = 16
voci_rects = [pygame.Rect(0, 0, 300, 40) for _ in range(NUM_VOCI_MENU)]
VOCI_VISIBILI = 7

campo_surface = None
velo = None

def aggiorna_font():
    global font_score, font_timer, font_btn, font_start, font_menu, font_nome, font_titolo
    font_score = pygame.font.Font(None, max(26, int(HEIGHT * 0.055)))
    font_timer = pygame.font.Font(None, max(24, int(HEIGHT * 0.046)))
    font_btn = pygame.font.Font(None, max(20, int(HEIGHT * 0.036)))
    font_start = pygame.font.Font(None, max(32, int(HEIGHT * 0.06)))
    font_menu = pygame.font.Font(None, max(22, int(HEIGHT * 0.036)))
    font_nome = pygame.font.Font(None, max(15, int(HEIGHT * 0.022)))
    font_titolo = pygame.font.Font(None, max(48, int(HEIGHT * 0.14)))

def costruisci_superficie_campo():
    global campo_surface
    campo_surface = pygame.Surface((WIDTH, HEIGHT))
    campo_surface.fill(VERDE_SCURO)
    pygame.draw.rect(campo_surface, VERDE_CAMPO, CAMPO_RECT)
    if grafica_alta:
        n = 10
        w = CAMPO_RECT.width / n
        for i in range(0, n, 2):
            pygame.draw.rect(campo_surface, (30, 128, 30), (int(CAMPO_RECT.left + i * w), CAMPO_RECT.top, int(w) + 1, CAMPO_RECT.height))
    pygame.draw.rect(campo_surface, BIANCO, CAMPO_RECT, 3)
    cx, cy = CAMPO_RECT.center
    pygame.draw.line(campo_surface, BIANCO, (cx, CAMPO_RECT.top), (cx, CAMPO_RECT.bottom), 3)
    pygame.draw.circle(campo_surface, BIANCO, (cx, cy), int(CAMPO_RECT.height * 0.16), 3)
    pygame.draw.circle(campo_surface, BIANCO, (cx, cy), 5)
    aw, ah = int(CAMPO_RECT.width * 0.14), int(CAMPO_RECT.height * 0.56)
    gw, gh = int(CAMPO_RECT.width * 0.05), int(CAMPO_RECT.height * 0.34)
    for lato in ("casa", "ospiti"):
        if lato == "casa":
            ra = pygame.Rect(CAMPO_RECT.left, cy - ah // 2, aw, ah)
            rg = pygame.Rect(CAMPO_RECT.left, cy - gh // 2, gw, gh)
            porta = pygame.Rect(CAMPO_RECT.left - 14, PORTA_Y1, 14, PORTA_ALTEZZA)
        else:
            ra = pygame.Rect(CAMPO_RECT.right - aw, cy - ah // 2, aw, ah)
            rg = pygame.Rect(CAMPO_RECT.right - gw, cy - gh // 2, gw, gh)
            porta = pygame.Rect(CAMPO_RECT.right, PORTA_Y1, 14, PORTA_ALTEZZA)
        pygame.draw.rect(campo_surface, BIANCO, ra, 3)
        pygame.draw.rect(campo_surface, BIANCO, rg, 3)
        pygame.draw.rect(campo_surface, GRIGIO_TRASP, porta)
        pygame.draw.rect(campo_surface, BIANCO, porta, 3)

def calcola_geometria():
    global WIDTH, HEIGHT, MARGINE_X, MARGINE_Y, CAMPO_RECT
    global PORTA_ALTEZZA, PORTA_Y1, PORTA_Y2
    global joy_centro, joy_raggio, btn_tiro_centro, btn_passa_centro
    global btn_cambia_centro, btn_raggio, velo

    WIDTH, HEIGHT = screen.get_size()
    aggiorna_font()

    MARGINE_X = int(WIDTH * 0.02)
    MARGINE_Y = int(HEIGHT * 0.08)
    CAMPO_RECT = pygame.Rect(MARGINE_X, MARGINE_Y, WIDTH - 2 * MARGINE_X, HEIGHT - 2 * MARGINE_Y)
    PORTA_ALTEZZA = int(CAMPO_RECT.height * 0.28)
    PORTA_Y1 = CAMPO_RECT.centery - PORTA_ALTEZZA // 2
    PORTA_Y2 = CAMPO_RECT.centery + PORTA_ALTEZZA // 2

    joy_centro = (int(WIDTH * 0.14), int(HEIGHT * 0.78))
    joy_raggio = int(min(WIDTH, HEIGHT) * 0.12 * scala_comandi)
    btn_tiro_centro = (int(WIDTH * 0.88), int(HEIGHT * 0.76))
    btn_passa_centro = (int(WIDTH * 0.75), int(HEIGHT * 0.84))
    btn_cambia_centro = (int(WIDTH * 0.86), int(HEIGHT * 0.56))
    btn_raggio = int(min(WIDTH, HEIGHT) * 0.075 * scala_comandi)

    btn_start_rect.size = (int(WIDTH * 0.38), int(HEIGHT * 0.14))
    btn_start_rect.center = (WIDTH // 2, int(HEIGHT * 0.72))

    btn_resume_rect.size = (int(WIDTH * 0.36), int(HEIGHT * 0.13))
    btn_resume_rect.center = (WIDTH // 2, int(HEIGHT * 0.58))

    top_btn_h = max(32, int(MARGINE_Y * 0.76))
    top_btn_y = (MARGINE_Y - top_btn_h) // 2
    btn_gear_rect.size = (int(WIDTH * 0.14), top_btn_h)
    btn_gear_rect.topright = (WIDTH - MARGINE_X, top_btn_y)

    btn_pause_rect.size = (int(WIDTH * 0.14), top_btn_h)
    btn_pause_rect.topright = (btn_gear_rect.left - int(WIDTH * 0.015), top_btn_y)

    mw, mh = int(WIDTH * 0.72), int(HEIGHT * 0.86)
    menu_box.size = (mw, mh)
    menu_box.center = (WIDTH // 2, HEIGHT // 2 + int(HEIGHT * 0.02))

    btn_scroll_up.size = (56, 34)
    btn_scroll_up.topright = (menu_box.right - 14, menu_box.top + 10)

    btn_scroll_down.size = (56, 34)
    btn_scroll_down.bottomright = (menu_box.right - 14, menu_box.bottom - 10)

    bw = int(mw * 0.82)
    top_area = menu_box.top + 54
    bottom_area = menu_box.bottom - 50
    area_utile = max(120, bottom_area - top_area)
    gap = area_utile // VOCI_VISIBILI
    bh = max(30, int(gap * 0.82))

    for i, r in enumerate(voci_rects):
        slot = i % VOCI_VISIBILI
        r.size = (bw, bh)
        r.centerx = menu_box.centerx - 20
        r.top = top_area + slot * gap

    velo = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    velo.fill((0, 0, 0, 155))
    costruisci_superficie_campo()

calcola_geometria()

class Palla:
    def __init__(self, x, y, raggio):
        self.x = float(x)
        self.y = float(y)
        self.vx = 0.0
        self.vy = 0.0
        self.raggio = raggio

    def disegna(self, surface):
        if grafica_alta:
            pygame.draw.circle(surface, VERDE_SCURO, (int(self.x) + 3, int(self.y) + 3), self.raggio)
        pygame.draw.circle(surface, NERO, (int(self.x), int(self.y)), self.raggio + 2)
        pygame.draw.circle(surface, BIANCO, (int(self.x), int(self.y)), self.raggio)

class Persona:
    def __init__(self, x, y, raggio, colore, colore_scuro, ruolo="ARB", nome=""):
        self.x = float(x)
        self.y = float(y)
        self.vx = 0.0
        self.vy = 0.0
        self.raggio = raggio
        self.colore = colore
        self.colore_scuro = colore_scuro
        self.ruolo = ruolo
        self.nome = nome
        self.angolo = 0.0
        self.passo_fase = random.uniform(0, math.pi * 2)
        self.stamina = 100.0
        self.vel_max_base = max(2.5, WIDTH * 0.0036)
        self._cache_nome = None
        self._cache_font = None
        self._etichetta = None
        self._ombra = None

    def muovi_verso(self, target_x, target_y, intensita=1.0):
        dx = target_x - self.x
        dy = target_y - self.y
        dist = math.hypot(dx, dy)
        if dist > 6:
            fattore_arrivo = min(1.0, dist / 45.0)
            fattore_fatica = 0.75 + 0.25 * (self.stamina / 100.0)
            vel_des = self.vel_max_base * intensita * fattore_arrivo * fattore_fatica
            self.vx += ((dx / dist) * vel_des - self.vx) * 0.18
            self.vy += ((dy / dist) * vel_des - self.vy) * 0.18
        else:
            self.vx *= 0.80
            self.vy *= 0.80

    def applica_fisica(self, tutti):
        for altro in tutti:
            if altro is not self:
                dx = self.x - altro.x
                dy = self.y - altro.y
                dist = math.hypot(dx, dy)
                min_dist = self.raggio + altro.raggio + 4
                if 0 < dist < min_dist:
                    spinta = (min_dist - dist) * 0.08
                    self.vx += (dx / dist) * spinta
                    self.vy += (dy / dist) * spinta

        self.x = max(CAMPO_RECT.left - 8, min(CAMPO_RECT.right + 8, self.x + self.vx))
        self.y = max(CAMPO_RECT.top + self.raggio, min(CAMPO_RECT.bottom - self.raggio, self.y + self.vy))

        vel = math.hypot(self.vx, self.vy)
        if vel > 0.25:
            diff = (math.atan2(self.vy, self.vx) - self.angolo + math.pi) % (2 * math.pi) - math.pi
            self.angolo += diff * 0.24
            self.passo_fase += vel * 0.28
            if vel > self.vel_max_base * 0.85:
                self.stamina = max(30.0, self.stamina - 0.06)
            else:
                self.stamina = min(100.0, self.stamina + 0.05)
        else:
            self.stamina = min(100.0, self.stamina + 0.12)

    def disegna(self, surface):
        ix, iy = int(self.x), int(self.y)
        r = self.raggio
        ca, sa = math.cos(self.angolo), math.sin(self.angolo)
        px, py = -sa, ca

        vel = math.hypot(self.vx, self.vy)
        osc = math.sin(self.passo_fase) * min(r * 0.75, vel * 2.1) if grafica_alta else 0.0

        if grafica_alta:
            pygame.draw.ellipse(surface, VERDE_SCURO, (ix - r, iy + int(r * 0.3), r * 2, int(r * 0.9)))

        spess_gamba = max(3, int(r * 0.28))
        for lato in (-1, 1):
            passo = osc * lato
            gx = ix + px * (r * 0.35 * lato) + ca * passo
            gy = iy + py * (r * 0.35 * lato) + sa * passo
            pygame.draw.line(surface, self.colore_scuro, (ix + px * (r * 0.3 * lato), iy + py * (r * 0.3 * lato)), (gx, gy), spess_gamba)
            pygame.draw.circle(surface, NERO, (int(gx + ca * 2), int(gy + sa * 2)), max(3, int(r * 0.25)))

        spess_braccio = max(2, int(r * 0.24))
        for lato in (-1, 1):
            osc_b = -osc * lato * 0.85
            sx = ix + px * (r * 0.78 * lato)
            sy = iy + py * (r * 0.78 * lato)
            mx = sx + ca * (r * 0.3 + osc_b) + px * (r * 0.15 * lato)
            my = sy + sa * (r * 0.3 + osc_b) + py * (r * 0.15 * lato)
            pygame.draw.line(surface, self.colore, (sx, sy), (mx, my), spess_braccio)
            pygame.draw.circle(surface, (235, 195, 160), (int(mx), int(my)), max(2, int(r * 0.18)))

        punti_busto = [
            (ix + px * r * 0.85 - ca * r * 0.35, iy + py * r * 0.85 - sa * r * 0.35),
            (ix - px * r * 0.85 - ca * r * 0.35, iy - py * r * 0.85 - sa * r * 0.35),
            (ix - px * r * 0.65 + ca * r * 0.45, iy - py * r * 0.65 + sa * r * 0.45),
            (ix + px * r * 0.65 + ca * r * 0.45, iy + py * r * 0.65 + sa * r * 0.45),
        ]
        pygame.draw.polygon(surface, self.colore, punti_busto)
        pygame.draw.polygon(surface, NERO, punti_busto, 2)

        tx_testa = int(ix + ca * r * 0.22)
        ty_testa = int(iy + sa * r * 0.22)
        r_testa = max(4, int(r * 0.52))
        pygame.draw.circle(surface, NERO, (tx_testa, ty_testa), r_testa + 1)
        pygame.draw.circle(surface, (235, 195, 160), (tx_testa, ty_testa), r_testa)
        nuca_x = int(tx_testa - ca * r_testa * 0.45)
        nuca_y = int(ty_testa - sa * r_testa * 0.45)
        pygame.draw.circle(surface, (35, 25, 20), (nuca_x, nuca_y), max(3, int(r_testa * 0.72)))

        if grafica_alta and self.nome and self.ruolo != "ARB":
            if self._cache_nome != self.nome or self._cache_font is not font_nome:
                self._cache_nome = self.nome
                self._cache_font = font_nome
                self._etichetta = font_nome.render(self.nome, True, BIANCO)
                self._ombra = font_nome.render(self.nome, True, NERO)
            tx = ix - self._etichetta.get_width() // 2
            ty = iy + r + 5
            surface.blit(self._ombra, (tx + 1, ty + 1))
            surface.blit(self._etichetta, (tx, ty))

class Giocatore(Persona):
    def __init__(self, x, y, raggio, colore, colore_scuro, lato, home_x, home_y, ruolo, nome=""):
        super().__init__(x, y, raggio, colore, colore_scuro, ruolo, nome)
        self.lato = lato
        self.home_x = home_x
        self.home_y = home_y
        self.ox = random.uniform(-18, 18)
        self.oy = random.uniform(-18, 18)
        self.timer = random.randint(20, 70)

    def aggiorna_ia(self, palla, vicino):
        self.timer -= 1
        if self.timer <= 0:
            self.ox = random.uniform(-22, 22)
            self.oy = random.uniform(-22, 22)
            self.timer = random.randint(45, 110)

        if vicino:
            self.muovi_verso(palla.x + palla.vx * 5, palla.y + palla.vy * 5, 1.05)
        elif self.ruolo == "GK":
            target_y = max(PORTA_Y1 + 12, min(PORTA_Y2 - 12, palla.y))
            self.muovi_verso(self.home_x, target_y, 0.9)
        else:
            raw_x = self.home_x + (palla.x - CAMPO_RECT.centerx) * 0.42 + self.ox
            raw_y = self.home_y + (palla.y - CAMPO_RECT.centery) * 0.28 + self.oy
            tx = max(CAMPO_RECT.left + 25, min(CAMPO_RECT.right - 25, raw_x))
            ty = max(CAMPO_RECT.top + 25, min(CAMPO_RECT.bottom - 25, raw_y))
            self.muovi_verso(tx, ty, 0.78)

class Arbitro(Persona):
    def __init__(self, x, y, raggio, colore):
        super().__init__(x, y, raggio, colore, NERO, "ARB", "")
        self.vel_max_base *= 0.7

    def aggiorna_ia(self, palla):
        tx = CAMPO_RECT.centerx + (palla.x - CAMPO_RECT.centerx) * 0.8
        ty = palla.y - self.raggio * 3
        tx = max(CAMPO_RECT.left + 20, min(CAMPO_RECT.right - 20, tx))
        ty = max(CAMPO_RECT.top + 20, min(CAMPO_RECT.bottom - 20, ty))
        self.muovi_verso(tx, ty, 0.6)


def mostra_avviso(testo, durata=2.2):
    global avviso_arbitro, avviso_timer
    avviso_arbitro = testo
    avviso_timer = durata

def aggiorna_colori_e_nomi():
    col_c, scuro_c, _ = SQUADRE_REALI[squadra_casa_id]
    col_o, scuro_o, _ = SQUADRE_REALI[squadra_ospiti_id]
    for idx, g in enumerate(squadra_casa):
        g.colore, g.colore_scuro = col_c, scuro_c
        g.nome = nomi_casa[idx % len(nomi_casa)]
    for idx, g in enumerate(squadra_ospiti):
        g.colore, g.colore_scuro = col_o, scuro_o
        g.nome = nomi_ospiti[idx % len(nomi_ospiti)]

    occupati = {
        (col_c[0] // 40, col_c[1] // 40, col_c[2] // 40),
        (col_o[0] // 40, col_o[1] // 40, col_o[2] // 40),
    }
    if (255 // 40, 140 // 40, 0) not in occupati:
        arbitro.colore = (255, 140, 0)
    elif (255 // 40, 225 // 40, 30 // 40) not in occupati:
        arbitro.colore = (255, 225, 30)
    else:
        arbitro.colore = (0, 215, 245)

def applica_modulo_squadra(squadra, lato, nome_modulo, riposiziona_subito=False):
    posizioni = FORMAZIONI[nome_modulo]
    raggio = max(8, int(min(WIDTH, HEIGHT) * 0.02))
    vel_base = max(2.5, WIDTH * 0.0036)
    for g, (rx, ry, ruolo) in zip(squadra, posizioni):
        if lato == "casa":
            hx = CAMPO_RECT.left + CAMPO_RECT.width * (rx * 0.65)
        else:
            hx = CAMPO_RECT.right - CAMPO_RECT.width * (rx * 0.65)
        hy = CAMPO_RECT.top + CAMPO_RECT.height * ry
        g.home_x, g.home_y, g.ruolo = hx, hy, ruolo
        g.raggio = raggio
        g.vel_max_base = vel_base
        if riposiziona_subito:
            g.x, g.y, g.vx, g.vy = hx, hy, 0.0, 0.0

def crea_squadra(lato, id_squadra, nome_modulo="4-4-2", lista_nomi=None):
    giocatori = []
    raggio = max(8, int(min(WIDTH, HEIGHT) * 0.02))
    colore, colore_scuro, rosa_def = SQUADRE_REALI[id_squadra]
    nomi = lista_nomi if lista_nomi else rosa_def
    posizioni = FORMAZIONI[nome_modulo]

    for idx in range(len(posizioni)):
        rx, ry, ruolo = posizioni[idx]
        if lato == "casa":
            hx = CAMPO_RECT.left + CAMPO_RECT.width * (rx * 0.65)
        else:
            hx = CAMPO_RECT.right - CAMPO_RECT.width * (rx * 0.65)
        hy = CAMPO_RECT.top + CAMPO_RECT.height * ry
        nome_g = nomi[idx % len(nomi)]
        g = Giocatore(hx, hy, raggio, colore, colore_scuro, lato, hx, hy, ruolo, nome_g)
        g.angolo = 0.0 if lato == "casa" else math.pi
        giocatori.append(g)
    return giocatori

def trova_compagno(giocatore, squadra):
    migliore, best_score = None, -99999
    dx_dir, dy_dir = math.cos(giocatore.angolo), math.sin(giocatore.angolo)
    verso_attacco = 1.0 if giocatore.lato == "casa" else -1.0
    for c in squadra:
        if c is not giocatore:
            dx, dy = c.x - giocatore.x, c.y - giocatore.y
            dist = math.hypot(dx, dy)
            if 40 < dist < WIDTH * 0.45:
                avanzamento = dx * verso_attacco * 0.2
                score = ((dx * dx_dir + dy * dy_dir) / dist) * 200 - dist * 0.35 + avanzamento
                if score > best_score:
                    best_score, migliore = score, c
    return migliore

def reset_posizioni(casa, ospiti, palla, arbitro):
    global ultimo_passaggio
    ultimo_passaggio = None
    palla.x = float(CAMPO_RECT.centerx)
    palla.y = float(CAMPO_RECT.centery)
    palla.vx = 0.0
    palla.vy = 0.0

    arbitro.x = float(CAMPO_RECT.centerx)
    arbitro.y = float(CAMPO_RECT.top + 35)
    arbitro.vx = 0.0
    arbitro.vy = 0.0
    arbitro.angolo = math.pi / 2

    for g in casa:
        g.x, g.y, g.vx, g.vy, g.angolo = g.home_x, g.home_y, 0.0, 0.0, 0.0
    for g in ospiti:
        g.x, g.y, g.vx, g.vy, g.angolo = g.home_x, g.home_y, 0.0, 0.0, math.pi

def get_squadre_ruoli():
    if squadra_controllata == "casa":
        return squadra_casa, squadra_ospiti
    return squadra_ospiti, squadra_casa

def in_fuorigioco(ricevente, lato_attacco, difensori, palla_obj):
    if not fuorigioco_attivo or len(difensori) < 2:
        return False
    margine = 4
    if lato_attacco == "casa":
        if ricevente.x <= CAMPO_RECT.centerx:
            return False
        penultimo = sorted((d.x for d in difensori), reverse=True)[1]
        return ricevente.x > penultimo + margine and ricevente.x > palla_obj.x + margine
    if ricevente.x >= CAMPO_RECT.centerx:
        return False
    penultimo = sorted(d.x for d in difensori)[1]
    return ricevente.x < penultimo - margine and ricevente.x < palla_obj.x - margine
squadra_casa = crea_squadra("casa", squadra_casa_id, modulo_casa, nomi_casa)
squadra_ospiti = crea_squadra("ospiti", squadra_ospiti_id, modulo_ospiti, nomi_ospiti)
palla = Palla(CAMPO_RECT.centerx, CAMPO_RECT.centery, max(5, int(min(WIDTH, HEIGHT) * 0.012)))
arbitro = Arbitro(CAMPO_RECT.centerx, CAMPO_RECT.top + 35, max(8, int(min(WIDTH, HEIGHT) * 0.02)), (255, 140, 0))
aggiorna_colori_e_nomi()
reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)

possessore = None
tempo_possesso = 0
ultimo_calciatore = None
timer_calcio = 0
pausa_timer = 0.0
reset_pendente = False
congela_timer = 0.0
congela_lato = None
giocatore_attivo = None
joy_vec = (0.0, 0.0)
tocchi = {}
usa_dita = False

comandi_cache = {}

def costruisci_comandi():
    comandi_cache.clear()

    def cerchio(raggio, colore, etichetta, alpha=125):
        s = pygame.Surface((raggio * 2 + 4, raggio * 2 + 4), pygame.SRCALPHA)
        c = (raggio + 2, raggio + 2)
        pygame.draw.circle(s, (colore[0], colore[1], colore[2], alpha), c, raggio)
        pygame.draw.circle(s, (255, 255, 255, 200), c, raggio, 3)
        if etichetta:
            t = font_btn.render(etichetta, True, BIANCO)
            s.blit(t, t.get_rect(center=c))
        return s

    comandi_cache["joy"] = cerchio(joy_raggio, (255, 255, 255), "", 70)
    comandi_cache["stick"] = cerchio(max(12, joy_raggio // 2), (255, 255, 255), "", 160)
    comandi_cache["tiro"] = cerchio(btn_raggio, (230, 60, 60), "TIRO")
    comandi_cache["passa"] = cerchio(btn_raggio, VERDE_BTN, "PASSA")
    comandi_cache["cambia"] = cerchio(btn_raggio, CIANO_BTN, "CAMBIA")

costruisci_comandi()

def ridimensiona_schermo():
    calcola_geometria()
    costruisci_comandi()
    palla.raggio = max(5, int(min(WIDTH, HEIGHT) * 0.012))
    arbitro.raggio = max(8, int(min(WIDTH, HEIGHT) * 0.02))
    arbitro.vel_max_base = max(2.5, WIDTH * 0.0036) * 0.7
    applica_modulo_squadra(squadra_casa, "casa", modulo_casa, not partita_avviata)
    applica_modulo_squadra(squadra_ospiti, "ospiti", modulo_ospiti, not partita_avviata)
    if not partita_avviata:
        reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)

def reset_input_touch():
    global joy_vec
    joy_vec = (0.0, 0.0)
    tocchi.clear()

def azzera_possesso():
    global possessore, tempo_possesso, ultimo_calciatore, timer_calcio, ultimo_passaggio
    possessore = None
    tempo_possesso = 0
    ultimo_calciatore = None
    timer_calcio = 0
    ultimo_passaggio = None

def ha_palla(g):
    return possessore is g and math.hypot(palla.x - g.x, palla.y - g.y) < g.raggio + palla.raggio + 10

def puo_calciare(g):
    return math.hypot(palla.x - g.x, palla.y - g.y) <= g.raggio + palla.raggio + 14

def scegli_attivo(escludi=None):
    squadra_umana, _ = get_squadre_ruoli()
    candidati = [g for g in squadra_umana if g.ruolo != "GK" and g is not escludi]
    if not candidati:
        candidati = list(squadra_umana)
    return min(candidati, key=lambda g: math.hypot(g.x - palla.x, g.y - palla.y))

def palla_in_area(g):
    if g.lato == "casa":
        dx = palla.x - CAMPO_RECT.left
    else:
        dx = CAMPO_RECT.right - palla.x
    return dx < CAMPO_RECT.width * 0.14 and abs(palla.y - CAMPO_RECT.centery) < CAMPO_RECT.height * 0.3

def calcia(g, angolo, velocita, umano=False):
    global possessore, tempo_possesso, ultimo_calciatore, timer_calcio
    dist = g.raggio + palla.raggio + 3
    palla.x = g.x + math.cos(angolo) * dist
    palla.y = g.y + math.sin(angolo) * dist
    palla.y = max(CAMPO_RECT.top + palla.raggio, min(CAMPO_RECT.bottom - palla.raggio, palla.y))
    palla.vx = math.cos(angolo) * velocita
    palla.vy = math.sin(angolo) * velocita
    ultimo_calciatore = g
    timer_calcio = 18
    possessore = None
    tempo_possesso = 0
    if umano:
        vibra_dispositivo(0.5, 90)

def tira(g, umano=False):
    goal_x = CAMPO_RECT.right if g.lato == "casa" else CAMPO_RECT.left
    ang = g.angolo
    ty = random.uniform(PORTA_Y1 + 10, PORTA_Y2 - 10)
    ang_porta = math.atan2(ty - g.y, goal_x - g.x)
    if umano:
        diff = (ang_porta - g.angolo + math.pi) % (2 * math.pi) - math.pi
        if abs(diff) < 0.9:
            ang = ang_porta
    else:
        ang = ang_porta
    calcia(g, ang, WIDTH * 0.0105, umano)

def assegna_fuorigioco(ricevente, passante):
    global possessore, congela_timer, congela_lato, ultimo_passaggio
    palla.x, palla.y = ricevente.x, ricevente.y
    palla.vx = palla.vy = 0.0
    possessore = None
    ultimo_passaggio = None
    congela_lato = passante.lato
    congela_timer = 1.8
    mostra_avviso("FUORIGIOCO!")
    riproduci_suono(suono_fischio)
    vibra_dispositivo(0.6, 160)

def passa(g, umano=False):
    global ultimo_passaggio, giocatore_attivo
    squadra = squadra_casa if g.lato == "casa" else squadra_ospiti
    avversari = squadra_ospiti if g.lato == "casa" else squadra_casa
    c = trova_compagno(g, squadra)
    if c is None:
        ang = 0.0 if g.lato == "casa" else math.pi
        calcia(g, ang, WIDTH * 0.008, umano)
        return
    if in_fuorigioco(c, g.lato, avversari, palla):
        assegna_fuorigioco(c, g)
        return
    tx, ty = c.x + c.vx * 10, c.y + c.vy * 10
    dist = math.hypot(tx - g.x, ty - g.y)
    ang = math.atan2(ty - g.y, tx - g.x)
    vel = max(WIDTH * 0.004, min(WIDTH * 0.011, dist * 0.017))
    calcia(g, ang, vel, umano)
    ultimo_passaggio = c
    if umano and g is giocatore_attivo:
        giocatore_attivo = c
def assegna_fallo(colpevole, vittima):
    global possessore, cooldown_fallo, congela_timer, congela_lato, timer_calcio
    palla.x = vittima.x + math.cos(vittima.angolo) * (vittima.raggio + palla.raggio + 2)
    palla.y = vittima.y + math.sin(vittima.angolo) * (vittima.raggio + palla.raggio + 2)
    palla.vx = palla.vy = 0.0
    possessore = vittima
    timer_calcio = 0
    cooldown_fallo = 3.0
    congela_lato = colpevole.lato
    congela_timer = 1.5
    mostra_avviso("FALLO!")
    riproduci_suono(suono_fischio)
    vibra_dispositivo(0.7, 200)

def segna_gol(lato_segnante):
    global gol_casa, gol_ospiti, pausa_timer, reset_pendente
    if lato_segnante == "casa":
        gol_casa += 1
        nome = nome_casa
    else:
        gol_ospiti += 1
        nome = nome_ospiti
    palla.vx = palla.vy = 0.0
    pausa_timer = 2.8
    reset_pendente = True
    mostra_avviso("GOL! " + nome, 2.6)
    riproduci_suono(suono_fischio)
    riproduci_suono(suono_tifo)
    vibra_dispositivo(1.0, 450)

def aggiorna_palla():
    palla.x += palla.vx
    palla.y += palla.vy
    palla.vx *= 0.985
    palla.vy *= 0.985
    if math.hypot(palla.vx, palla.vy) < 0.05:
        palla.vx = palla.vy = 0.0
    r = palla.raggio
    if palla.y - r < CAMPO_RECT.top:
        palla.y = CAMPO_RECT.top + r
        palla.vy = abs(palla.vy) * 0.7
    elif palla.y + r > CAMPO_RECT.bottom:
        palla.y = CAMPO_RECT.bottom - r
        palla.vy = -abs(palla.vy) * 0.7
    in_porta = PORTA_Y1 <= palla.y <= PORTA_Y2
    if in_porta:
        if palla.x < CAMPO_RECT.left:
            segna_gol("ospiti")
        elif palla.x > CAMPO_RECT.right:
            segna_gol("casa")
    elif palla.x - r < CAMPO_RECT.left:
        palla.x = CAMPO_RECT.left + r
        palla.vx = abs(palla.vx) * 0.7
    elif palla.x + r > CAMPO_RECT.right:
        palla.x = CAMPO_RECT.right - r
        palla.vx = -abs(palla.vx) * 0.7

def gestisci_contatti():
    global possessore, tempo_possesso, ultimo_passaggio
    migliore, mdist = None, 1e9
    for g in squadra_casa + squadra_ospiti:
        if g is ultimo_calciatore and timer_calcio > 0:
            continue
        if congela_timer > 0 and g.lato == congela_lato:
            continue
        d = math.hypot(palla.x - g.x, palla.y - g.y)
        if d < g.raggio + palla.raggio and d < mdist:
            migliore, mdist = g, d
    if migliore is None:
        return
    g = migliore
    if falli_attivi and cooldown_fallo <= 0 and possessore is not None and possessore is not g and possessore.lato != g.lato and ha_palla(possessore):
        vrel = math.hypot(g.vx - possessore.vx, g.vy - possessore.vy)
        if vrel > g.vel_max_base * 0.9 and random.random() < 0.15:
            assegna_fallo(g, possessore)
            return
    if possessore is not g:
        possessore = g
        tempo_possesso = 0
        ultimo_passaggio = None
    dx, dy = palla.x - g.x, palla.y - g.y
    d = math.hypot(dx, dy) or 0.001
    r = g.raggio + palla.raggio
    palla.x = g.x + dx / d * r
    palla.y = g.y + dy / d * r
    palla.vx = g.vx * 1.08 + math.cos(g.angolo) * 0.5
    palla.vy = g.vy * 1.08 + math.sin(g.angolo) * 0.5

def ia_con_palla(g):
    porta_x = CAMPO_RECT.right if g.lato == "casa" else CAMPO_RECT.left
    if g.ruolo == "GK":
        if tempo_possesso > 35:
            passa(g)
        else:
            g.vx *= 0.8
            g.vy *= 0.8
        return
    if abs(porta_x - g.x) < WIDTH * 0.24 and random.random() < 0.05:
        tira(g)
        return
    if tempo_possesso > 30 and random.random() < 0.025:
        passa(g)
        return
    ty = CAMPO_RECT.centery + (g.home_y - CAMPO_RECT.centery) * 0.5
    g.muovi_verso(porta_x, ty, 0.95)
def vettore_input():
    jx, jy = joy_vec
    try:
        if modalita_editing is None:
            k = pygame.key.get_pressed()
            jx += int(bool(k[pygame.K_RIGHT] or k[pygame.K_d])) - int(bool(k[pygame.K_LEFT] or k[pygame.K_a]))
            jy += int(bool(k[pygame.K_DOWN] or k[pygame.K_s])) - int(bool(k[pygame.K_UP] or k[pygame.K_w]))
    except Exception:
        pass
    mag = math.hypot(jx, jy)
    if mag > 1.0:
        jx, jy = jx / mag, jy / mag
    return jx, jy

def controlla_umano(g):
    jx, jy = vettore_input()
    mag = math.hypot(jx, jy)
    if mag > 0.15:
        g.muovi_verso(g.x + jx / mag * 120, g.y + jy / mag * 120, min(1.0, mag) * 1.1)
    else:
        g.vx *= 0.85
        g.vy *= 0.85

def azione_tiro():
    global azione_buffer, buffer_timer
    g = giocatore_attivo
    if g and partita_avviata and not partita_finita and not gioco_in_pausa and pausa_timer <= 0:
        if puo_calciare(g) and not (g is ultimo_calciatore and timer_calcio > 0):
            tira(g, True)
            azione_buffer = None
        else:
            azione_buffer = "tiro"
            buffer_timer = 0.35

def azione_passa():
    global azione_buffer, buffer_timer
    g = giocatore_attivo
    if g and partita_avviata and not partita_finita and not gioco_in_pausa and pausa_timer <= 0:
        if puo_calciare(g) and not (g is ultimo_calciatore and timer_calcio > 0):
            passa(g, True)
            azione_buffer = None
        else:
            azione_buffer = "passa"
            buffer_timer = 0.35

def azione_cambia():
    global giocatore_attivo, azione_buffer
    if partita_avviata and not partita_finita and not gioco_in_pausa:
        giocatore_attivo = scegli_attivo(escludi=giocatore_attivo)
        azione_buffer = None

def aggiorna_partita(dt):
    global tempo_rimanente, partita_finita, pausa_timer, reset_pendente
    global congela_timer, cooldown_fallo, timer_calcio, tempo_possesso, giocatore_attivo
    global azione_buffer, buffer_timer

    if timer_calcio > 0:
        timer_calcio -= 1
    tutti = squadra_casa + squadra_ospiti

    if pausa_timer > 0:
        pausa_timer -= dt
        for g in tutti:
            g.vx *= 0.8
            g.vy *= 0.8
            g.applica_fisica(tutti)
        arbitro.vx *= 0.8
        arbitro.vy *= 0.8
        arbitro.applica_fisica(tutti)
        if pausa_timer <= 0 and reset_pendente:
            reset_pendente = False
            azzera_possesso()
            reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)
            giocatore_attivo = scegli_attivo()
        return

    tempo_rimanente -= dt
    if tempo_rimanente <= 0:
        tempo_rimanente = 0.0
        partita_finita = True
        riproduci_suono(suono_fischio)
        riproduci_suono(suono_tifo)
        vibra_dispositivo(0.8, 400)
        return

    cooldown_fallo = max(0.0, cooldown_fallo - dt)
    if congela_timer > 0:
        congela_timer -= dt

    squadra_umana, _ = get_squadre_ruoli()
    if giocatore_attivo is None or giocatore_attivo not in squadra_umana:
        giocatore_attivo = scegli_attivo()

    if azione_buffer is not None:
        buffer_timer -= dt
        if buffer_timer <= 0:
            azione_buffer = None
        elif giocatore_attivo and puo_calciare(giocatore_attivo) and not (giocatore_attivo is ultimo_calciatore and timer_calcio > 0):
            if azione_buffer == "tiro":
                tira(giocatore_attivo, True)
            elif azione_buffer == "passa":
                passa(giocatore_attivo, True)
            azione_buffer = None

    vel_palla = math.hypot(palla.vx, palla.vy)
    squadra_con_palla = None
    if possessore is not None and ha_palla(possessore):
        squadra_con_palla = possessore.lato

    for squadra, lato in ((squadra_casa, "casa"), (squadra_ospiti, "ospiti")):
        umano = squadra is squadra_umana
        candidati = [g for g in squadra if g.ruolo != "GK" and not (umano and g is giocatore_attivo)]
        piu_vicino = None
        if squadra_con_palla != lato:
            if ultimo_passaggio is not None and ultimo_passaggio.lato == lato and vel_palla > 0.8 and ultimo_passaggio in candidati:
                piu_vicino = ultimo_passaggio
            elif candidati:
                piu_vicino = min(candidati, key=lambda p: math.hypot(p.x - palla.x, p.y - palla.y))
        for g in squadra:
            if congela_timer > 0 and lato == congela_lato:
                g.vx *= 0.8
                g.vy *= 0.8
            elif umano and g is giocatore_attivo:
                controlla_umano(g)
            elif ha_palla(g):
                ia_con_palla(g)
            else:
                if g.ruolo == "GK":
                    vicino = palla_in_area(g)
                else:
                    vicino = g is piu_vicino
                g.aggiorna_ia(palla, vicino)

    for g in tutti:
        g.applica_fisica(tutti)
    arbitro.aggiorna_ia(palla)
    arbitro.applica_fisica(tutti)

    aggiorna_palla()
    if pausa_timer <= 0:
        gestisci_contatti()
    if possessore is not None and ha_palla(possessore):
        tempo_possesso += 1
    else:
        tempo_possesso = 0

def reset_partita(avvia=True):
    global gol_casa, gol_ospiti, tempo_rimanente, partita_avviata, partita_finita
    global gioco_in_pausa, pausa_timer, reset_pendente, congela_timer, giocatore_attivo
    global avviso_timer, azione_buffer
    gol_casa = gol_ospiti = 0
    tempo_rimanente = float(durata_partita)
    partita_finita = False
    gioco_in_pausa = False
    pausa_timer = 0.0
    reset_pendente = False
    congela_timer = 0.0
    avviso_timer = 0.0
    azione_buffer = None
    reset_input_touch()
    azzera_possesso()
    reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)
    giocatore_attivo = scegli_attivo()
    partita_avviata = avvia
    if avvia:
        riproduci_suono(suono_fischio)

def prossimo_in_lista(lista, valore, vietato=None):
    i = lista.index(valore)
    for _ in range(len(lista)):
        i = (i + 1) % len(lista)
        if lista[i] != vietato:
            return lista[i]
    return valore

def cambia_squadra_id(lato, nuovo):
    global squadra_casa_id, squadra_ospiti_id, nome_casa, nome_ospiti, nomi_casa, nomi_ospiti
    if lato == "casa":
        squadra_casa_id = nuovo
        nome_casa = nuovo
        nomi_casa = list(SQUADRE_REALI[nuovo][2])
    else:
        squadra_ospiti_id = nuovo
        nome_ospiti = nuovo
        nomi_ospiti = list(SQUADRE_REALI[nuovo][2])
    aggiorna_colori_e_nomi()

def etichette_menu():
    def sn(v):
        return "SI" if v else "NO"
    return [
        "CASA: " + squadra_casa_id,
        "OSPITI: " + squadra_ospiti_id,
        "MODULO CASA: " + modulo_casa,
        "MODULO OSPITI: " + modulo_ospiti,
        "TU CONTROLLI: " + ("CASA" if squadra_controllata == "casa" else "OSPITI"),
        "DURATA: %d s" % durata_partita,
        "FUORIGIOCO: " + sn(fuorigioco_attivo),
        "FALLI: " + sn(falli_attivi),
        "AUDIO: " + sn(audio_attivo),
        "VIBRAZIONE: " + sn(vibrazione_attiva),
        "GRAFICA ALTA: " + sn(grafica_alta),
        "PULSANTI TOUCH: " + sn(mostra_pulsanti_touch),
        "DIM. COMANDI: %d%%" % int(round(scala_comandi * 100)),
        "MODIFICA NOMI CASA",
        "MODIFICA NOMI OSPITI",
        "NUOVA PARTITA",
    ]

def nomi_in_modifica():
    return nomi_casa if modalita_editing == "casa" else nomi_ospiti

def apri_editing(lato):
    global modalita_editing, indice_giocatore_edit, testo_editing
    modalita_editing = lato
    indice_giocatore_edit = 0
    testo_editing = nomi_in_modifica()[0]
    try:
        pygame.key.start_text_input()
    except Exception:
        pass

def salva_nome_edit():
    t = testo_editing.strip()
    if t:
        nomi = nomi_in_modifica()
        nomi[indice_giocatore_edit] = t[:14]
        aggiorna_colori_e_nomi()

def chiudi_editing():
    global modalita_editing
    salva_nome_edit()
    modalita_editing = None
    try:
        pygame.key.stop_text_input()
    except Exception:
        pass

def azione_menu(i):
    global squadra_controllata, durata_partita, fuorigioco_attivo, falli_attivi
    global audio_attivo, vibrazione_attiva, grafica_alta, mostra_pulsanti_touch
    global scala_comandi, modulo_casa, modulo_ospiti, menu_aperto, giocatore_attivo
    if i == 0:
        cambia_squadra_id("casa", prossimo_in_lista(LISTA_SQUADRE, squadra_casa_id, squadra_ospiti_id))
        reset_partita(partita_avviata)
    elif i == 1:
        cambia_squadra_id("ospiti", prossimo_in_lista(LISTA_SQUADRE, squadra_ospiti_id, squadra_casa_id))
        reset_partita(partita_avviata)
    elif i == 2:
        modulo_casa = prossimo_in_lista(LISTA_FORMAZIONI, modulo_casa)
        applica_modulo_squadra(squadra_casa, "casa", modulo_casa, not partita_avviata)
        if not partita_avviata:
            reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)
    elif i == 3:
        modulo_ospiti = prossimo_in_lista(LISTA_FORMAZIONI, modulo_ospiti)
        applica_modulo_squadra(squadra_ospiti, "ospiti", modulo_ospiti, not partita_avviata)
        if not partita_avviata:
            reset_posizioni(squadra_casa, squadra_ospiti, palla, arbitro)
    elif i == 4:
        squadra_controllata = "ospiti" if squadra_controllata == "casa" else "casa"
        giocatore_attivo = scegli_attivo()
    elif i == 5:
        durata_partita = prossimo_in_lista(DURATE_DISPONIBILI, durata_partita)
        reset_partita(partita_avviata)
    elif i == 6:
        fuorigioco_attivo = not fuorigioco_attivo
    elif i == 7:
        falli_attivi = not falli_attivi
    elif i == 8:
        audio_attivo = not audio_attivo
    elif i == 9:
        vibrazione_attiva = not vibrazione_attiva
        if vibrazione_attiva:
            vibra_dispositivo(0.5, 120)
    elif i == 10:
        grafica_alta = not grafica_alta
        costruisci_superficie_campo()
    elif i == 11:
        mostra_pulsanti_touch = not mostra_pulsanti_touch
    elif i == 12:
        valori = (0.7, 0.85, 1.0, 1.15, 1.3)
        piu_vicino = min(range(len(valori)), key=lambda k: abs(valori[k] - scala_comandi))
        scala_comandi = valori[(piu_vicino + 1) % len(valori)]
        calcola_geometria()
        costruisci_comandi()
    elif i == 13:
        apri_editing("casa")
    elif i == 14:
        apri_editing("ospiti")
    elif i == 15:
        reset_partita(True)
        menu_aperto = False

def click_menu(pos):
    global scroll_menu, menu_aperto
    if btn_scroll_up.collidepoint(pos):
        scroll_menu = max(0, scroll_menu - 1)
        return
    if btn_scroll_down.collidepoint(pos):
        scroll_menu = min(NUM_VOCI_MENU - VOCI_VISIBILI, scroll_menu + 1)
        return
    for slot in range(VOCI_VISIBILI):
        i = scroll_menu + slot
        if i < NUM_VOCI_MENU and voci_rects[slot].collidepoint(pos):
            azione_menu(i)
            return
    if not menu_box.collidepoint(pos):
        menu_aperto = False

def rect_edit():
    box = pygame.Rect(0, 0, int(WIDTH * 0.62), int(HEIGHT * 0.52))
    box.center = (WIDTH // 2, HEIGHT // 2)
    campo = pygame.Rect(0, 0, int(box.width * 0.88), int(HEIGHT * 0.09))
    campo.midtop = (box.centerx, box.top + int(HEIGHT * 0.17))
    bh = int(HEIGHT * 0.09)
    gap = int(box.width * 0.02)
    bw = int((box.width * 0.92 - 3 * gap) / 4)
    x0 = box.left + int(box.width * 0.04)
    y = box.bottom - bh - int(HEIGHT * 0.03)
    nomi_b = ("prec", "succ", "salva", "esci")
    bt = {n: pygame.Rect(x0 + k * (bw + gap), y, bw, bh) for k, n in enumerate(nomi_b)}
    return {"box": box, "campo": campo, **bt}

def click_editing(pos):
    global indice_giocatore_edit, testo_editing
    r = rect_edit()
    nomi = nomi_in_modifica()
    if r["prec"].collidepoint(pos):
        salva_nome_edit()
        indice_giocatore_edit = (indice_giocatore_edit - 1) % len(nomi)
        testo_editing = nomi[indice_giocatore_edit]
    elif r["succ"].collidepoint(pos):
        salva_nome_edit()
        indice_giocatore_edit = (indice_giocatore_edit + 1) % len(nomi)
        testo_editing = nomi[indice_giocatore_edit]
    elif r["salva"].collidepoint(pos):
        salva_nome_edit()
    elif r["esci"].collidepoint(pos):
        chiudi_editing()

def disegna_bottone(surface, rect, testo, colore, font=None, colore_testo=BIANCO):
    font = font or font_btn
    pygame.draw.rect(surface, colore, rect, border_radius=12)
    pygame.draw.rect(surface, BIANCO, rect, 2, border_radius=12)
    t = font.render(testo, True, colore_testo)
    surface.blit(t, t.get_rect(center=rect.center))

def disegna_hud(surface):
    cy = MARGINE_Y // 2
    secondi = int(math.ceil(tempo_rimanente))
    t = font_timer.render("%02d:%02d" % (secondi // 60, secondi % 60), True, BIANCO)
    surface.blit(t, t.get_rect(midleft=(MARGINE_X + 6, cy)))
    testo = "%s  %d - %d  %s" % (nome_casa, gol_casa, gol_ospiti, nome_ospiti)
    s = font_score.render(testo, True, BIANCO)
    centro_hud = (MARGINE_X + 90 + btn_pause_rect.left) // 2
    rect = s.get_rect(center=(centro_hud, cy))
    surface.blit(s, rect)
    for centro, col in (((rect.left - 18, cy), SQUADRE_REALI[squadra_casa_id][0]), ((rect.right + 18, cy), SQUADRE_REALI[squadra_ospiti_id][0])):
        pygame.draw.circle(surface, NERO, centro, 10)
        pygame.draw.circle(surface, col, centro, 8)

def disegna_comandi(surface):
    if not mostra_pulsanti_touch or not comandi_cache:
        return
    c = comandi_cache
    surface.blit(c["joy"], c["joy"].get_rect(center=joy_centro))
    sx = joy_centro[0] + joy_vec[0] * joy_raggio
    sy = joy_centro[1] + joy_vec[1] * joy_raggio
    surface.blit(c["stick"], c["stick"].get_rect(center=(int(sx), int(sy))))
    for nome, centro in (("tiro", btn_tiro_centro), ("passa", btn_passa_centro), ("cambia", btn_cambia_centro)):
        surface.blit(c[nome], c[nome].get_rect(center=centro))

def disegna_avviso(surface):
    if avviso_timer > 0 and avviso_arbitro:
        t = font_start.render(avviso_arbitro, True, GIALLO_ORO)
        r = t.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.2)))
        fondo = r.inflate(40, 20)
        pygame.draw.rect(surface, (0, 0, 0), fondo, border_radius=12)
        pygame.draw.rect(surface, GIALLO_ORO, fondo, 2, border_radius=12)
        surface.blit(t, r)

def disegna_schermata_pausa(surface):
    surface.blit(velo, (0, 0))
    t = font_titolo.render("PAUSA", True, GIALLO_ORO)
    surface.blit(t, t.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.34))))
    s = font_menu.render("Tocca RIPRENDI per tornare in campo", True, GRIGIO_TRASP)
    surface.blit(s, s.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.45))))
    disegna_bottone(surface, btn_resume_rect, "RIPRENDI", VERDE_BTN, font_start)

def disegna_menu(surface):
    surface.blit(velo, (0, 0))
    pygame.draw.rect(surface, (30, 34, 40), menu_box, border_radius=18)
    pygame.draw.rect(surface, BIANCO, menu_box, 3, border_radius=18)
    titolo = font_start.render("IMPOSTAZIONI", True, GIALLO_ORO)
    surface.blit(titolo, titolo.get_rect(midtop=(menu_box.centerx - 20, menu_box.top + 8)))
    etichette = etichette_menu()
    for slot in range(VOCI_VISIBILI):
        i = scroll_menu + slot
        if i >= NUM_VOCI_MENU:
            break
        r = voci_rects[slot]
        pygame.draw.rect(surface, (70, 76, 92), r, border_radius=10)
        pygame.draw.rect(surface, (150, 160, 180), r, 2, border_radius=10)
        t = font_menu.render(etichette[i], True, BIANCO)
        surface.blit(t, t.get_rect(midleft=(r.left + 16, r.centery)))
    disegna_bottone(surface, btn_scroll_up, "SU", (70, 76, 92))
    disegna_bottone(surface, btn_scroll_down, "GIU", (70, 76, 92))

def disegna_editing(surface):
    surface.blit(velo, (0, 0))
    r = rect_edit()
    pygame.draw.rect(surface, (30, 34, 40), r["box"], border_radius=18)
    pygame.draw.rect(surface, BIANCO, r["box"], 3, border_radius=18)
    nomi = nomi_in_modifica()
    squadra = squadra_casa if modalita_editing == "casa" else squadra_ospiti
    ruolo = squadra[indice_giocatore_edit].ruolo
    titolo = font_menu.render("GIOCATORE %d/%d  (%s)" % (indice_giocatore_edit + 1, len(nomi), ruolo), True, GIALLO_ORO)
    surface.blit(titolo, titolo.get_rect(midtop=(r["box"].centerx, r["box"].top + int(HEIGHT * 0.05))))
    pygame.draw.rect(surface, (15, 15, 20), r["campo"], border_radius=10)
    pygame.draw.rect(surface, BIANCO, r["campo"], 2, border_radius=10)
    cursore = "|" if (pygame.time.get_ticks() // 500) % 2 == 0 else ""
    t = font_start.render(testo_editing + cursore, True, BIANCO)
    surface.blit(t, t.get_rect(midleft=(r["campo"].left + 14, r["campo"].centery)))
    disegna_bottone(surface, r["prec"], "PREC", (70, 76, 92))
    disegna_bottone(surface, r["succ"], "SUCC", (70, 76, 92))
    disegna_bottone(surface, r["salva"], "SALVA", VERDE_BTN)
    disegna_bottone(surface, r["esci"], "FINE", (200, 60, 60))

def disegna_schermata_inizio(surface):
    surface.blit(velo, (0, 0))
    t = font_titolo.render("CALCIO", True, GIALLO_ORO)
    surface.blit(t, t.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.3))))
    s = font_start.render("%s  vs  %s" % (nome_casa, nome_ospiti), True, BIANCO)
    surface.blit(s, s.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.5))))
    h = font_btn.render("Squadre, moduli e regole si cambiano dal MENU", True, GRIGIO_TRASP)
    surface.blit(h, h.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.58))))
    disegna_bottone(surface, btn_start_rect, "INIZIA", VERDE_BTN, font_start)

def disegna_schermata_fine(surface):
    surface.blit(velo, (0, 0))
    t = font_titolo.render("FINE PARTITA", True, GIALLO_ORO)
    surface.blit(t, t.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.28))))
    s = font_start.render("%s  %d - %d  %s" % (nome_casa, gol_casa, gol_ospiti, nome_ospiti), True, BIANCO)
    surface.blit(s, s.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.46))))
    if gol_casa > gol_ospiti:
        esito = "Vince " + nome_casa
    elif gol_ospiti > gol_casa:
        esito = "Vince " + nome_ospiti
    else:
        esito = "Pareggio"
    e = font_menu.render(esito, True, GRIGIO_TRASP)
    surface.blit(e, e.get_rect(center=(WIDTH // 2, int(HEIGHT * 0.56))))
    disegna_bottone(surface, btn_start_rect, "RIGIOCA", VERDE_BTN, font_start)

def disegna_tutto(surface):
    surface.blit(campo_surface, (0, 0))
    for p in sorted(squadra_casa + squadra_ospiti + [arbitro], key=lambda q: q.y):
        p.disegna(surface)
    palla.disegna(surface)
    if partita_avviata and not partita_finita and giocatore_attivo is not None:
        pygame.draw.circle(surface, GIALLO_ORO, (int(giocatore_attivo.x), int(giocatore_attivo.y)), giocatore_attivo.raggio + 6, 3)
        if puo_calciare(giocatore_attivo):
            pygame.draw.circle(surface, BIANCO, (int(giocatore_attivo.x), int(giocatore_attivo.y)), giocatore_attivo.raggio + 11, 2)
    disegna_hud(surface)
    disegna_avviso(surface)
    if partita_avviata and not partita_finita and not gioco_in_pausa:
        disegna_comandi(surface)
    if not partita_avviata:
        disegna_schermata_inizio(surface)
    elif partita_finita:
        disegna_schermata_fine(surface)
    elif gioco_in_pausa and not menu_aperto:
        disegna_schermata_pausa(surface)
    if menu_aperto:
        disegna_menu(surface)

    if partita_avviata and not partita_finita:
        disegna_bottone(surface, btn_pause_rect, "RIPRENDI" if gioco_in_pausa else "PAUSA", VERDE_BTN if gioco_in_pausa else ARANCIO_BTN)
    disegna_bottone(surface, btn_gear_rect, "CHIUDI" if menu_aperto else "MENU", (60, 60, 70))
    if modalita_editing is not None:
        disegna_editing(surface)
def aggiorna_joy(pos):
    global joy_vec
    dx = (pos[0] - joy_centro[0]) / float(joy_raggio)
    dy = (pos[1] - joy_centro[1]) / float(joy_raggio)
    mag = math.hypot(dx, dy)
    if mag > 1.0:
        dx, dy = dx / mag, dy / mag
    joy_vec = (dx, dy)

def alterna_pausa():
    global gioco_in_pausa
    if partita_avviata and not partita_finita and not menu_aperto:
        gioco_in_pausa = not gioco_in_pausa
        reset_input_touch()

def premuto(fid, pos):
    global menu_aperto, gioco_in_pausa
    if modalita_editing is not None:
        click_editing(pos)
        return
    if btn_gear_rect.collidepoint(pos):
        menu_aperto = not menu_aperto
        reset_input_touch()
        return
    if partita_avviata and not partita_finita and btn_pause_rect.collidepoint(pos):
        if menu_aperto:
            menu_aperto = False
        alterna_pausa()
        return
    if menu_aperto:
        click_menu(pos)
        return
    if not partita_avviata or partita_finita:
        if btn_start_rect.collidepoint(pos):
            reset_partita(True)
        return
    if gioco_in_pausa:
        if btn_resume_rect.collidepoint(pos):
            gioco_in_pausa = False
            reset_input_touch()
        return
    if not mostra_pulsanti_touch:
        return
    if math.hypot(pos[0] - joy_centro[0], pos[1] - joy_centro[1]) < joy_raggio * 1.6:
        tocchi[fid] = "joy"
        aggiorna_joy(pos)
    elif math.hypot(pos[0] - btn_tiro_centro[0], pos[1] - btn_tiro_centro[1]) < btn_raggio * 1.3:
        azione_tiro()
    elif math.hypot(pos[0] - btn_passa_centro[0], pos[1] - btn_passa_centro[1]) < btn_raggio * 1.3:
        azione_passa()
    elif math.hypot(pos[0] - btn_cambia_centro[0], pos[1] - btn_cambia_centro[1]) < btn_raggio * 1.3:
        azione_cambia()

def mosso(fid, pos):
    if tocchi.get(fid) == "joy":
        aggiorna_joy(pos)

def rilasciato(fid):
    global joy_vec
    if tocchi.pop(fid, None) == "joy":
        joy_vec = (0.0, 0.0)

def gestisci_tasto(event):
    global menu_aperto, testo_editing
    if modalita_editing is not None:
        if event.key == pygame.K_RETURN:
            salva_nome_edit()
        elif event.key == pygame.K_ESCAPE:
            chiudi_editing()
        elif event.key == pygame.K_BACKSPACE:
            testo_editing = testo_editing[:-1]
        elif not hasattr(pygame, "TEXTINPUT") and event.unicode and event.unicode.isprintable():
            if len(testo_editing) < 14:
                testo_editing += event.unicode
        return
    if event.key == pygame.K_ESCAPE:
        menu_aperto = not menu_aperto
        reset_input_touch()
        return
    if event.key == pygame.K_p:
        alterna_pausa()
        return
    if menu_aperto or gioco_in_pausa:
        return
    if not partita_avviata or partita_finita:
        if event.key in (pygame.K_RETURN, pygame.K_SPACE):
            reset_partita(True)
        return
    if event.key == pygame.K_SPACE:
        azione_tiro()
    elif event.key in (pygame.K_x, pygame.K_z):
        azione_passa()
    elif event.key in (pygame.K_c, pygame.K_TAB):
        azione_cambia()

running = True
while running:
    dt = min(0.05, clock.tick(60) / 1000.0)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        elif event.type in (pygame.VIDEORESIZE, getattr(pygame, "WINDOWSIZECHANGED", -1)):
            ridimensiona_schermo()
            reset_input_touch()
        elif event.type == getattr(pygame, "WINDOWFOCUSLOST", -1):
            reset_input_touch()
            if partita_avviata and not partita_finita:
                gioco_in_pausa = True
        elif event.type == pygame.KEYDOWN:
            gestisci_tasto(event)
        elif event.type == pygame.TEXTINPUT:
            if modalita_editing is not None and len(testo_editing) < 14:
                testo_editing += event.text
        elif event.type == pygame.MOUSEWHEEL:
            if menu_aperto and modalita_editing is None:
                scroll_menu = max(0, min(NUM_VOCI_MENU - VOCI_VISIBILI, scroll_menu - event.y))
        elif event.type == pygame.FINGERDOWN:
            usa_dita = True
            premuto(("f", event.finger_id), (event.x * WIDTH, event.y * HEIGHT))
        elif event.type == pygame.FINGERMOTION:
            mosso(("f", event.finger_id), (event.x * WIDTH, event.y * HEIGHT))
        elif event.type == pygame.FINGERUP:
            rilasciato(("f", event.finger_id))
        elif event.type == pygame.MOUSEBUTTONDOWN and not usa_dita and event.button == 1:
            premuto("mouse", event.pos)
        elif event.type == pygame.MOUSEMOTION and not usa_dita:
            mosso("mouse", event.pos)
        elif event.type == pygame.MOUSEBUTTONUP and not usa_dita and event.button == 1:
            rilasciato("mouse")

    if avviso_timer > 0 and not gioco_in_pausa and not menu_aperto:
        avviso_timer -= dt

    if partita_avviata and not partita_finita and not gioco_in_pausa and not menu_aperto and modalita_editing is None:
        aggiorna_partita(dt)

    disegna_tutto(screen)
    pygame.display.flip()

pygame.quit()
