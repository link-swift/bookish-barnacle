# bookish-barnacle
一个五子棋项目
"""
优雅五子棋 - Gobang (Elegant Five-in-a-Row)
一个基于 Pygame 的五子棋游戏，支持双人对战与人机对战。
"""

import sys
import os as _os
import math
import pygame

# ==================== 常量定义 ====================

# 窗口设置
WINDOW_WIDTH = 820
WINDOW_HEIGHT = 620

# 棋盘基础
BOARD_SIZE = 15
CELL_SIZE = 36

# 边框层次
FRAME_OUTER = 16
FRAME_INNER = 6
BOARD_PADDING = 34

# 计算坐标
GRID_WIDTH = (BOARD_SIZE - 1) * CELL_SIZE
GRID_HEIGHT = (BOARD_SIZE - 1) * CELL_SIZE
BOARD_TOTAL_W = GRID_WIDTH + BOARD_PADDING * 2 + (FRAME_OUTER + FRAME_INNER) * 2
BOARD_TOTAL_H = GRID_HEIGHT + BOARD_PADDING * 2 + (FRAME_OUTER + FRAME_INNER) * 2
BOARD_LEFT = 28
BOARD_TOP = (WINDOW_HEIGHT - BOARD_TOTAL_H) // 2
OFFSET_X = BOARD_LEFT + FRAME_OUTER + FRAME_INNER + BOARD_PADDING
OFFSET_Y = BOARD_TOP + FRAME_OUTER + FRAME_INNER + BOARD_PADDING

# 右侧面板
PANEL_LEFT = BOARD_LEFT + BOARD_TOTAL_W + 20
PANEL_WIDTH = WINDOW_WIDTH - PANEL_LEFT - 16

# 坐标标签
COL_LABELS = [chr(ord('A') + i) for i in range(BOARD_SIZE)]
ROW_LABELS = [str(i + 1) for i in range(BOARD_SIZE)]

# ---------- 颜色体系（柔和雅致） ----------
# 背景
COLOR_BG = (240, 234, 220)
COLOR_PANEL_BG = (248, 244, 236)

# 棋盘木质框架
COLOR_FRAME_OUTER = (110, 70, 38)
COLOR_FRAME_HIGHLIGHT = (155, 108, 60)
COLOR_FRAME_SHADOW = (72, 42, 20)
COLOR_FRAME_INNER = (188, 148, 96)

# 棋盘表面
COLOR_BOARD_SURFACE = (214, 184, 136)

# 网格线
COLOR_GRID_LINE = (62, 44, 22)

# 棋子
COLOR_BLACK = (28, 28, 28)
COLOR_WHITE = (248, 248, 248)

# 高亮
COLOR_LAST_MOVE = (220, 60, 60)

# 文字
COLOR_TEXT = (55, 36, 18)
COLOR_TEXT_MUTED = (140, 120, 90)
COLOR_LABEL = (105, 75, 45)

# 按钮
BTN_W = 112
BTN_H = 36
BTN_RADIUS = 18
BTN_GAP = 12
BTN_COLOR_MODE = (120, 140, 155)
BTN_COLOR_MODE_HOVER = (145, 165, 180)
BTN_COLOR_PRIMARY = (160, 130, 90)
BTN_COLOR_PRIMARY_HOVER = (185, 152, 108)
BTN_COLOR_DANGER = (175, 95, 85)
BTN_COLOR_DANGER_HOVER = (200, 115, 100)
BTN_COLOR_UNDO = (145, 125, 95)
BTN_COLOR_UNDO_HOVER = (170, 148, 115)
BTN_TEXT_COLOR = (255, 252, 245)
BTN_SHADOW_COLOR = (0, 0, 0, 60)
BTN_BORDER = (0, 0, 0, 30)

# 棋子
STONE_RADIUS = CELL_SIZE // 2 - 2

# 动画帧计数器
VICTORY_BANNER_ANIM_FRAMES = 45  # 横幅入场动画帧数


class GobangGame:
    """五子棋游戏主类。"""

    def __init__(self):
        pygame.init()
        self.screen = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
        pygame.display.set_caption("优雅五子棋")

        # 加载中文字体（跨平台路径）
        font_paths = [
            # Windows
            "C:/Windows/Fonts/msyh.ttc",
            "C:/Windows/Fonts/simsun.ttc",
            "C:/Windows/Fonts/simhei.ttf",
            # macOS
            "/System/Library/Fonts/PingFang.ttc",
            "/System/Library/Fonts/Hiragino Sans GB.ttc",
            "/Library/Fonts/Arial Unicode.ttf",
            # Linux
            "/usr/share/fonts/truetype/droid/DroidSansFallbackFull.ttf",
            "/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc",
            "/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc",
            "/usr/share/fonts/truetype/wqy/wqy-microhei.ttc",
        ]
        font_path = None
        for p in font_paths:
            if _os.path.exists(p):
                font_path = p
                break

        if font_path:
            self.font_path = font_path
            self.font_large   = pygame.font.Font(font_path, 38)
            self.font_medium  = pygame.font.Font(font_path, 24)
            self.font_normal  = pygame.font.Font(font_path, 19)
            self.font_small   = pygame.font.Font(font_path, 15)
            self.font_banner  = pygame.font.Font(font_path, 36)
            # 首页专用字体（避免每帧创建）
            self.font_home_title = pygame.font.Font(font_path, 46)
            self.font_home_sub   = pygame.font.Font(font_path, 24)
            self.font_home_hint  = pygame.font.Font(font_path, 17)
            self.font_home_btn   = pygame.font.Font(font_path, 20)
        else:
            self.font_path = None
            # 使用 SysFont 作为回退（至少尝试系统默认中文字体）
            _sys_fonts = ["microsoftyahei", "simsun", "simhei",
                          "pingfang", "notosanscjk", "wqyzenhei"]
            _chosen = None
            for _sf in _sys_fonts:
                _chosen = pygame.font.SysFont(_sf, 24)
                # 如果能渲染基本中文就采用
                _test = _chosen.render("中", True, (0, 0, 0))
                if _test.get_width() > 10:
                    break
                _chosen = None
            self.font_large   = _chosen or pygame.font.Font(None, 38)
            self.font_medium  = _chosen or pygame.font.Font(None, 24)
            self.font_normal  = _chosen or pygame.font.Font(None, 19)
            self.font_small   = _chosen or pygame.font.Font(None, 15)
            self.font_banner  = _chosen or pygame.font.Font(None, 36)
            # 首页专用字体
            self.font_home_title = _chosen or pygame.font.Font(None, 46)
            self.font_home_sub   = _chosen or pygame.font.Font(None, 24)
            self.font_home_hint  = _chosen or pygame.font.Font(None, 17)
            self.font_home_btn   = _chosen or pygame.font.Font(None, 20)

        self.clock = pygame.time.Clock()
        self.hover_pos = None
        self.hovered_btn = None
        self.buttons = self._build_buttons()
        self.home_buttons = self._build_home_buttons()
        self.exit_flag = False

        # 动画状态
        self.frame_count = 0           # 全局帧计数器

        # 首页状态
        self.show_home = True          # 是否显示首页（模式选择）
        self.game_mode = 0             # 对战模式：0=双人对战，1=人机对战

        # 首页缓存（避免每帧重建 Surface / Font）
        self._home_glow_surf = None
        self._home_glow_surf_size = None  # 用于检测窗口尺寸变化

        self.reset_game()

    # ==================== 游戏状态 ====================

    def reset_game(self):
        self.board = [[0] * BOARD_SIZE for _ in range(BOARD_SIZE)]
        self.current_player = 1
        self.last_move = None
        self.game_over = False
        self.winner = 0
        self.win_line = []
        self.hover_pos = None
        self.move_history = []
        self.toast_message = ""
        self.toast_timer = 0

        # game_mode 在 __init__ 中已初始化，此处不重置
        # show_home 在 __init__ 中已初始化，不在此重置
        self.ai_pending = False
        self.ai_move_pos = None
        self.ai_timer = 0

        self.frame_count = 0  # 重置帧计数（用于动画）

    # ==================== 坐标转换 ====================

    def screen_to_board(self, mouse_x, mouse_y):
        rel_x = mouse_x - OFFSET_X
        rel_y = mouse_y - OFFSET_Y
        col = round(rel_x / CELL_SIZE)
        row = round(rel_y / CELL_SIZE)
        if 0 <= row < BOARD_SIZE and 0 <= col < BOARD_SIZE:
            nx = OFFSET_X + col * CELL_SIZE
            ny = OFFSET_Y + row * CELL_SIZE
            if abs(mouse_x - nx) <= CELL_SIZE // 2 and abs(mouse_y - ny) <= CELL_SIZE // 2:
                return row, col
        return None

    # ==================== 落子与胜负 ====================

    def place_stone(self, row, col):
        if self.game_over or self.board[row][col] != 0:
            return False
        self.move_history.append((row, col, self.current_player))
        self.board[row][col] = self.current_player
        self.last_move = (row, col)
        has_won, self.win_line = self.check_win(row, col)
        if has_won:
            self.game_over = True
            self.winner = self.current_player
            self.frame_count = 0  # 触发横幅动画
        elif self.check_draw():
            self.game_over = True
            self.winner = -1
            self.frame_count = 0
        else:
            self.current_player = 3 - self.current_player
        return True

    def check_win(self, row, col):
        player = self.board[row][col]
        directions = [(0, 1), (1, 0), (1, 1), (1, -1)]
        for dr, dc in directions:
            positions = [(row, col)]
            r, c = row + dr, col + dc
            while 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and self.board[r][c] == player:
                positions.append((r, c))
                r += dr
                c += dc
            r, c = row - dr, col - dc
            while 0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE and self.board[r][c] == player:
                positions.append((r, c))
                r -= dr
                c -= dc
            if len(positions) >= 5:
                return True, positions
        return False, []

    def check_draw(self):
        for row in self.board:
            if 0 in row:
                return False
        return True

    # ==================== 按钮系统 ====================

    def _build_home_buttons(self):
        """首页模式选择按钮：双人对战 / 人机对战。"""
        w, h = 180, 48
        gap = 18
        cx = WINDOW_WIDTH // 2
        cy = WINDOW_HEIGHT // 2 + 38
        btns = []
        for i, (bid, btxt) in enumerate([
            ("pvp", "双人对战"),
            ("pve", "人机对战"),
        ]):
            rect = pygame.Rect(cx - w // 2, cy + i * (h + gap), w, h)
            btns.append({"id": bid, "text": btxt, "rect": rect})
        return btns

    def _build_buttons(self):
        """游戏内右侧控制面板按钮。"""
        total_h = BTN_H * 4 + BTN_GAP * 3
        panel_bottom = BOARD_TOP + BOARD_TOTAL_H
        start_y = panel_bottom - 16 - total_h
        btn_x = PANEL_LEFT + (PANEL_WIDTH - BTN_W) // 2
        buttons = []
        for i, (bid, btxt) in enumerate([
            ("mode",    "切换模式"),
            ("restart", "再来一局"),
            ("undo",    "悔    棋"),
            ("quit",    "退出游戏"),
        ]):
            rect = pygame.Rect(btn_x, start_y + i * (BTN_H + BTN_GAP), BTN_W, BTN_H)
            buttons.append({"id": bid, "text": btxt, "rect": rect})
        return buttons

    def _get_btn_under_mouse(self, mx, my):
        for btn in self.buttons:
            if btn["rect"].collidepoint(mx, my):
                return btn
        return None

    def _handle_btn_click(self, btn_id):
        if btn_id == "mode":
            self.toggle_mode()
        elif btn_id == "restart":
            self.ai_pending = False
            self.reset_game()
        elif btn_id == "undo":
            self.ai_pending = False
            if self.game_mode == 1:
                self.undo_move()
                self.undo_move()
            else:
                self.undo_move()
        elif btn_id == "quit":
            self.exit_flag = True

    def toggle_mode(self):
        self.game_mode = 1 - self.game_mode
        name = "人机对战" if self.game_mode == 1 else "双人对战"
        self._show_toast(f"已切换为 {name}")
        self.reset_game()

    # ==================== 悔棋 ====================

    def undo_move(self):
        if not self.move_history:
            self._show_toast("没有棋子可以悔棋")
            return
        row, col, player = self.move_history.pop()
        if not (0 <= row < BOARD_SIZE and 0 <= col < BOARD_SIZE):
            self._show_toast("悔棋数据异常，已跳过")
            return
        self.board[row][col] = 0
        if self.move_history:
            self.last_move = (self.move_history[-1][0], self.move_history[-1][1])
        else:
            self.last_move = None
        if self.game_over:
            self.game_over = False
            self.winner = 0
            self.win_line = []
        self.current_player = player
        self.hover_pos = None

    def _show_toast(self, message, duration=90):
        self.toast_message = message
        self.toast_timer = duration

    # ==================== AI 系统 ====================

    def ai_get_move(self):
        opponent, ai_player = 1, 2

        def evaluate(r, c, player):
            score = 0
            for dr, dc in [(0, 1), (1, 0), (1, 1), (1, -1)]:
                count, open_ends = 1, 0

                # 辅助函数：沿某个方向扫描连子与空位
                def _scan(sign):
                    nonlocal count, open_ends
                    for step in range(1, 5):
                        nr, nc = r + dr * step * sign, c + dc * step * sign
                        if 0 <= nr < BOARD_SIZE and 0 <= nc < BOARD_SIZE:
                            if self.board[nr][nc] == player:
                                count += 1
                            elif self.board[nr][nc] == 0:
                                open_ends += 1
                                break
                            else:
                                break
                        else:
                            break

                _scan(1)   # 正方向
                _scan(-1)  # 反方向

                if count >= 5:
                    score += 100000
                elif count == 4:
                    score += 10000 if open_ends == 2 else 3000
                elif count == 3:
                    score += 2000 if open_ends == 2 else 500
                elif count == 2:
                    score += 200 if open_ends == 2 else 50
                elif count == 1 and open_ends == 2:
                    score += 10
            return score

        best_score = -1
        best_move = (BOARD_SIZE // 2, BOARD_SIZE // 2)
        for row in range(BOARD_SIZE):
            for col in range(BOARD_SIZE):
                if self.board[row][col] != 0:
                    continue
                opp_s = evaluate(row, col, opponent)
                ai_s = evaluate(row, col, ai_player)
                if ai_s >= 100000:
                    return (row, col)
                if opp_s >= 100000:
                    return (row, col)
                total = max(ai_s, opp_s * 1.1)
                cd = abs(row - 7) + abs(col - 7)
                total += max(0, 14 - cd)
                if total > best_score:
                    best_score = total
                    best_move = (row, col)
        return best_move

    def ai_take_turn(self):
        if self.game_over:
            return
        move = self.ai_get_move()
        if move:
            self.ai_pending = True
            self.ai_move_pos = move
            self.ai_timer = 30

    def draw_home(self):
        """绘制首页（模式选择界面）。"""
        # 背景
        self.screen.fill(COLOR_BG)

        cx, cy = WINDOW_WIDTH // 2, WINDOW_HEIGHT // 2

        # 中心光晕圆（多层同心圆，由外到内更亮）—— 缓存避免每帧重建
        glow_radius = 210
        current_size = (glow_radius * 2, glow_radius * 2)
        if self._home_glow_surf is None or self._home_glow_surf_size != current_size:
            self._home_glow_surf = pygame.Surface(current_size, pygame.SRCALPHA)
            gc = glow_radius
            for r in range(glow_radius, 0, -2):
                ratio = r / glow_radius
                base = (232, 222, 200)
                a = int(35 * (1 - ratio ** 2))
                color = (base[0], base[1], base[2], a)
                pygame.draw.circle(self._home_glow_surf, color, (gc, gc), r)
            self._home_glow_surf_size = current_size
        self.screen.blit(self._home_glow_surf, (cx - glow_radius, cy - glow_radius))

        # 标题（使用预缓存的字体）
        title = self.font_home_title.render("优雅五子棋", True, (105, 70, 45))
        tr = title.get_rect(center=(cx, cy - 72))
        self.screen.blit(title, tr)

        # 英文副标题
        sub = self.font_home_sub.render("Gobang", True, (145, 120, 90))
        sr = sub.get_rect(center=(cx, cy - 34))
        self.screen.blit(sub, sr)

        # 提示文字
        hint = self.font_home_hint.render("请选择对战模式", True, (130, 110, 85))
        hr = hint.get_rect(center=(cx, cy + 2))
        self.screen.blit(hint, hr)

        # 首页按钮
        for btn in self.home_buttons:
            br = btn["rect"]
            hovered = (self.hovered_btn == btn["id"])

            # 按钮颜色
            fill = (185, 165, 138) if hovered else (170, 152, 125)
            border = (145, 125, 100)
            text_c = (60, 40, 22)

            # 阴影
            shadow = br.copy()
            shadow.x += 2
            shadow.y += 3
            pygame.draw.rect(self.screen, (160, 145, 120), shadow, border_radius=12)

            # 主体
            pygame.draw.rect(self.screen, fill, br, border_radius=12)
            pygame.draw.rect(self.screen, border, br, 1, border_radius=12)

            # 悬浮顶部高光（使用 SRCALPHA 表面实现半透明效果）
            if hovered:
                hl = br.inflate(-16, -br.height + 7)
                hl.top = br.top + 3
                hl_surf = pygame.Surface(hl.size, pygame.SRCALPHA)
                hl_surf.fill((255, 255, 255, 55))
                self.screen.blit(hl_surf, hl.topleft)
                text_c = (40, 25, 12)

            ts = self.font_home_btn.render(btn["text"], True, text_c)
            trect = ts.get_rect(center=br.center)
            self.screen.blit(ts, trect)


    def draw_board(self):
        # 背景
        self.screen.fill(COLOR_BG)

        # 面板底色 — 与棋盘外框上下对齐
        panel_rect = pygame.Rect(
            PANEL_LEFT, BOARD_TOP,
            PANEL_WIDTH + 16, BOARD_TOTAL_H
        )
        pygame.draw.rect(self.screen, COLOR_PANEL_BG, panel_rect)
        # 面板圆角边框
        pygame.draw.rect(self.screen, (200, 188, 160), panel_rect, 1, border_radius=4)

        # 各层矩形
        outer = pygame.Rect(BOARD_LEFT, BOARD_TOP, BOARD_TOTAL_W, BOARD_TOTAL_H)
        inner = pygame.Rect(
            BOARD_LEFT + FRAME_OUTER, BOARD_TOP + FRAME_OUTER,
            BOARD_TOTAL_W - FRAME_OUTER * 2, BOARD_TOTAL_H - FRAME_OUTER * 2)
        surface = pygame.Rect(
            BOARD_LEFT + FRAME_OUTER + FRAME_INNER,
            BOARD_TOP + FRAME_OUTER + FRAME_INNER,
            BOARD_TOTAL_W - (FRAME_OUTER + FRAME_INNER) * 2,
            BOARD_TOTAL_H - (FRAME_OUTER + FRAME_INNER) * 2)

        # 投影
        shadow = outer.copy()
        shadow.x += 5
        shadow.y += 5
        pygame.draw.rect(self.screen, (170, 155, 135), shadow, border_radius=5)

        # 外框
        pygame.draw.rect(self.screen, COLOR_FRAME_OUTER, outer, border_radius=5)
        pygame.draw.line(self.screen, COLOR_FRAME_HIGHLIGHT,
                         (outer.left + 4, outer.top + 2),
                         (outer.right - 4, outer.top + 2), 2)
        pygame.draw.line(self.screen, COLOR_FRAME_HIGHLIGHT,
                         (outer.left + 2, outer.top + 4),
                         (outer.left + 2, outer.bottom - 4), 2)
        pygame.draw.line(self.screen, COLOR_FRAME_SHADOW,
                         (outer.left + 4, outer.bottom - 2),
                         (outer.right - 4, outer.bottom - 2), 2)
        pygame.draw.line(self.screen, COLOR_FRAME_SHADOW,
                         (outer.right - 2, outer.top + 4),
                         (outer.right - 2, outer.bottom - 4), 2)

        # 内缘
        pygame.draw.rect(self.screen, COLOR_FRAME_INNER, inner)
        pygame.draw.rect(self.screen, (160, 120, 72),
                         inner.inflate(-2, -2), 1)

        # 棋盘表面
        pygame.draw.rect(self.screen, COLOR_BOARD_SURFACE, surface)

        # 木纹
        for i in range(1, 7):
            yo = surface.top + i * surface.height // 7
            c = (COLOR_BOARD_SURFACE[0] - 6 - i,
                 COLOR_BOARD_SURFACE[1] - 4 - i,
                 COLOR_BOARD_SURFACE[2] - 3 - i)
            pygame.draw.line(self.screen, c,
                             (surface.left + 14, yo),
                             (surface.right - 14, yo), 1)

        # 网格线
        for i in range(BOARD_SIZE):
            y = OFFSET_Y + i * CELL_SIZE
            x = OFFSET_X + i * CELL_SIZE
            pygame.draw.line(self.screen, COLOR_GRID_LINE,
                             (OFFSET_X, y), (OFFSET_X + GRID_WIDTH, y), 1)
            pygame.draw.line(self.screen, COLOR_GRID_LINE,
                             (x, OFFSET_Y), (x, OFFSET_Y + GRID_HEIGHT), 1)

        # 星位
        for r, c in [(3, 3), (3, 7), (3, 11), (7, 3), (7, 7), (7, 11),
                     (11, 3), (11, 7), (11, 11)]:
            cx, cy = OFFSET_X + c * CELL_SIZE, OFFSET_Y + r * CELL_SIZE
            pygame.draw.circle(self.screen, COLOR_GRID_LINE, (cx, cy), 4)

        # 坐标标签
        for i in range(BOARD_SIZE):
            cl = self.font_small.render(COL_LABELS[i], True, COLOR_LABEL)
            cr = cl.get_rect()
            cr.centerx = OFFSET_X + i * CELL_SIZE
            cr.bottom = OFFSET_Y - 10
            self.screen.blit(cl, cr)
            cr.bottom = OFFSET_Y + GRID_HEIGHT + BOARD_PADDING // 2 + 12
            self.screen.blit(cl, cr)

            rl = self.font_small.render(ROW_LABELS[i], True, COLOR_LABEL)
            rr = rl.get_rect()
            rr.centery = OFFSET_Y + i * CELL_SIZE
            rr.right = OFFSET_X - 10
            self.screen.blit(rl, rr)
            rr.left = OFFSET_X + GRID_WIDTH + 10
            self.screen.blit(rl, rr)

    # ==================== 绘制：棋子（带投影+立体感） ====================

    def draw_stone_with_shadow(self, cx, cy, base_color, shadow_color=(40, 30, 20, 70)):
        """绘制带投影的立体棋子。"""
        r = STONE_RADIUS
        size = r * 2 + 10

        # 投影
        shadow_surf = pygame.Surface((size, size), pygame.SRCALPHA)
        sx, sy = 3, 4
        for dr in range(r + 2, 0, -1):
            a = int(40 * (1 - dr / (r + 2)))
            pygame.draw.circle(shadow_surf, (*shadow_color[:3], a),
                               (size // 2 + sx, size // 2 + sy), dr)
        self.screen.blit(shadow_surf, (cx - size // 2, cy - size // 2))

        # 棋子主体
        stone_surf = pygame.Surface((size, size), pygame.SRCALPHA)
        sc = size // 2

        # 多层渐变（从外到内，暗到亮）
        for dr in range(r, 0, -1):
            ratio = dr / r
            brightness = 0.42 + ratio * 0.58
            shade = (min(255, int(base_color[0] * brightness)),
                     min(255, int(base_color[1] * brightness)),
                     min(255, int(base_color[2] * brightness)))
            pygame.draw.circle(stone_surf, (*shade, 255), (sc, sc), dr)

        # 主高光
        hl_r = max(3, r // 4)
        hl_x, hl_y = sc - r // 3, sc - r // 3
        hl_base = (min(255, base_color[0] + 170),
                   min(255, base_color[1] + 170),
                   min(255, base_color[2] + 170))
        for spot_r in range(hl_r, 0, -1):
            bright = 0.6 + 0.4 * (spot_r / hl_r)
            sc2 = (min(255, int(hl_base[0] * bright)),
                   min(255, int(hl_base[1] * bright)),
                   min(255, int(hl_base[2] * bright)))
            pygame.draw.circle(stone_surf, (*sc2, 255), (hl_x, hl_y), spot_r)

        # 底部反光（环境光）
        br_r = max(2, r // 5)
        br_x, br_y = sc + r // 4, sc + r // 4
        br_color = (min(255, base_color[0] + 60),
                    min(255, base_color[1] + 60),
                    min(255, base_color[2] + 60))
        for spot_r in range(br_r, 0, -1):
            a = int(60 * spot_r / br_r)
            pygame.draw.circle(stone_surf, (*br_color, a), (br_x, br_y), spot_r)

        # 白子描边
        if base_color == COLOR_WHITE:
            pygame.draw.circle(stone_surf, (135, 135, 135, 255), (sc, sc), r, 1)

        self.screen.blit(stone_surf, (cx - size // 2, cy - size // 2))

    def draw_ghost_stone(self, cx, cy, base_color):
        """绘制半透明预览虚影。"""
        r = STONE_RADIUS
        size = r * 2 + 10
        surf = pygame.Surface((size, size), pygame.SRCALPHA)
        sc = size // 2
        alpha = 90
        for dr in range(r, 0, -1):
            ratio = dr / r
            brightness = 0.45 + ratio * 0.55
            shade = (min(255, int(base_color[0] * brightness)),
                     min(255, int(base_color[1] * brightness)),
                     min(255, int(base_color[2] * brightness)))
            pygame.draw.circle(surf, (*shade, alpha), (sc, sc), dr)
        border = (min(255, base_color[0] + 100),
                  min(255, base_color[1] + 100),
                  min(255, base_color[2] + 100))
        pygame.draw.circle(surf, (*border, alpha + 40), (sc, sc), r, 1)
        self.screen.blit(surf, (cx - size // 2, cy - size // 2))

    def draw_stones(self):
        # 已落棋子
        for row in range(BOARD_SIZE):
            for col in range(BOARD_SIZE):
                if self.board[row][col] == 0:
                    continue
                cx = OFFSET_X + col * CELL_SIZE
                cy = OFFSET_Y + row * CELL_SIZE
                color = COLOR_BLACK if self.board[row][col] == 1 else COLOR_WHITE

                # 获胜连线：金色脉冲光晕
                if self.win_line and (row, col) in self.win_line:
                    pulse = 0.5 + 0.5 * math.sin(self.frame_count * 0.12)
                    glow_size = STONE_RADIUS * 2 + 16
                    glow_surf = pygame.Surface((glow_size, glow_size), pygame.SRCALPHA)
                    gc = glow_size // 2
                    for gr in range(STONE_RADIUS + 6, STONE_RADIUS - 1, -1):
                        a = int((40 + 55 * pulse) * (gr - STONE_RADIUS + 1) / 7)
                        pygame.draw.circle(glow_surf, (255, 210, 40, min(255, a)),
                                           (gc, gc), gr)
                    self.screen.blit(glow_surf, (cx - gc, cy - gc))

                self.draw_stone_with_shadow(cx, cy, color)

        # 最后落子标记
        if self.last_move:
            row, col = self.last_move
            cx = OFFSET_X + col * CELL_SIZE
            cy = OFFSET_Y + row * CELL_SIZE
            pygame.draw.circle(self.screen, COLOR_LAST_MOVE, (cx, cy), 5)
            pygame.draw.circle(self.screen, (*COLOR_LAST_MOVE, 120), (cx, cy), 8, 1)

        # 悬停预览
        if self.hover_pos and not self.game_over:
            row, col = self.hover_pos
            if self.board[row][col] == 0:
                cx = OFFSET_X + col * CELL_SIZE
                cy = OFFSET_Y + row * CELL_SIZE
                prev_c = COLOR_BLACK if self.current_player == 1 else COLOR_WHITE
                self.draw_ghost_stone(cx, cy, prev_c)

    # ==================== 绘制：胜利横幅（带动画） ====================

    def draw_victory_banner(self):
        if not self.game_over:
            return

        banner_h = 58
        anim_progress = min(1.0, self.frame_count / VICTORY_BANNER_ANIM_FRAMES)

        # 弹性缓出：-(t-1)² + 1
        t = anim_progress
        eased = -((t - 1) ** 2) + 1
        offset_y = int((1 - eased) * (-banner_h))

        # 横幅背景
        banner = pygame.Surface((WINDOW_WIDTH, banner_h), pygame.SRCALPHA)
        for y in range(banner_h):
            ratio = y / banner_h
            a = int((225 - ratio * 50) * eased)
            rr = max(0, int(30 - ratio * 12))
            gg = max(0, int(22 - ratio * 8))
            bb = max(0, int(16 - ratio * 5))
            banner.fill((rr, gg, bb, a), pygame.Rect(0, y, WINDOW_WIDTH, 1))
        self.screen.blit(banner, (0, offset_y))

        # 金色装饰线
        if eased > 0.3:
            la = int(eased * 255)
            pygame.draw.line(self.screen, (220, 180, 65, la),
                             (20, offset_y), (WINDOW_WIDTH - 20, offset_y), 3)
            bot_y = offset_y + banner_h - 1
            pygame.draw.line(self.screen, (200, 160, 45, la),
                             (0, bot_y), (WINDOW_WIDTH, bot_y), 2)

        # 文字（脉冲动画）
        pulse = 1.0 + 0.04 * math.sin(self.frame_count * 0.1)
        if not self.font_path:
            pulse = 1.0

        if self.winner == 1:
            win_text = "黑 棋 胜 利"
            win_color = (255, 215, 75)
            dot_clr = COLOR_BLACK
        elif self.winner == 2:
            win_text = "白 棋 胜 利"
            win_color = (255, 228, 115)
            dot_clr = COLOR_WHITE
        else:
            win_text = "平    局"
            win_color = (200, 188, 145)
            dot_clr = None

        # 带缩放感的文字
        if self.font_path and eased >= 0.2:
            fs = int(36 * pulse)
            wf = pygame.font.Font(self.font_path, max(20, fs))
        else:
            wf = self.font_banner
        ts = wf.render(win_text, True, win_color)
        tr = ts.get_rect(center=(WINDOW_WIDTH // 2, offset_y + banner_h // 2))
        self.screen.blit(ts, tr)

        # 两侧棋子图标
        if dot_clr and eased > 0.5:
            ir = 10
            ig = tr.width // 2 + 32
            iy = offset_y + banner_h // 2
            for side in (-1, 1):
                icx = WINDOW_WIDTH // 2 + side * ig
                pygame.draw.circle(self.screen, (50, 48, 42),
                                   (icx + 2, iy + 2), ir)
                pygame.draw.circle(self.screen, dot_clr, (icx, iy), ir)
                hl = (min(255, dot_clr[0] + 130),
                      min(255, dot_clr[1] + 130),
                      min(255, dot_clr[2] + 130))
                pygame.draw.circle(self.screen, hl, (icx - 3, iy - 3), 3)
                if dot_clr != COLOR_BLACK:
                    pygame.draw.circle(self.screen, (165, 165, 165),
                                       (icx, iy), ir, 1)

        # 提示
        if eased > 0.7:
            hs = self.font_small.render("按 R 重新开始", True, (215, 200, 160))
            hr = hs.get_rect(right=WINDOW_WIDTH - 16,
                             centery=offset_y + banner_h // 2)
            self.screen.blit(hs, hr)

    # ==================== 绘制：信息面板 ====================

    def draw_info(self):
        px = PANEL_LEFT
        pcx = PANEL_LEFT + PANEL_WIDTH // 2

        # 标题（面板顶部留出与棋盘上边距一致的间距）
        top_margin = BOARD_TOP + 18
        t = self.font_medium.render("优雅五子棋", True, COLOR_TEXT)
        tr = t.get_rect(center=(pcx, top_margin + 16))
        self.screen.blit(t, tr)

        # 装饰线
        ly = top_margin + 38
        self._draw_sep(px + 10, ly, PANEL_WIDTH - 20,
                       (200, 165, 75), 2)

        # 模式徽章
        badge_rect = pygame.Rect(pcx - 52, ly + 14, 104, 26)
        badge_bg = (145, 165, 180) if self.game_mode == 1 else (210, 195, 160)
        badge_border = (110, 130, 148) if self.game_mode == 1 else (175, 150, 110)
        pygame.draw.rect(self.screen, badge_bg, badge_rect, border_radius=13)
        pygame.draw.rect(self.screen, badge_border, badge_rect, 1, border_radius=13)
        mode_label = "人机对战" if self.game_mode == 1 else "双人对战"
        mt = self.font_small.render(mode_label, True, (255, 252, 245) if self.game_mode == 1 else (100, 75, 45))
        mr = mt.get_rect(center=badge_rect.center)
        self.screen.blit(mt, mr)

        # 分割线
        sep1_y = badge_rect.bottom + 14
        self._draw_sep(px + 16, sep1_y, PANEL_WIDTH - 32)

        # 回合信息（标签 + 文字 + 棋子水平排列）
        ty = sep1_y + 16
        ls = self.font_small.render("当前回合" if not self.game_over else "对局结束",
                                     True, COLOR_TEXT_MUTED)
        lr = ls.get_rect(center=(pcx, ty))
        self.screen.blit(ls, lr)

        # 回合状态文字与棋子颜色
        if self.game_over:
            if self.winner == -1:
                ttx, show_dot, dot_color = "平局", False, None
            else:
                ttx = "黑棋胜利" if self.winner == 1 else "白棋胜利"
                show_dot, dot_color = True, (COLOR_BLACK if self.winner == 1 else COLOR_WHITE)
        else:
            show_dot, dot_color = True, (COLOR_BLACK if self.current_player == 1 else COLOR_WHITE)
            if self.game_mode == 1:
                ttx = "你的回合" if self.current_player == 1 else "AI 思考中..."
            else:
                ttx = "黑棋回合" if self.current_player == 1 else "白棋回合"

        if self.game_over and self.winner != -1:
            tc = (205, 155, 35)
        elif self.game_over and self.winner == -1:
            tc = (140, 135, 110)
        else:
            tc = (52, 42, 32) if self.current_player == 1 else (135, 125, 105)

        # 回合文字 + 棋子指示器：水平排列，居中计算
        ty2 = ty + 28
        ts = self.font_medium.render(ttx, True, tc)
        tsw = ts.get_width()

        # 棋子半径 10px，整体宽度 = 文字宽 + 间距 + 棋子直径
        dot_r = 10
        dot_gap = 10
        if show_dot and dot_color:
            total_w = tsw + dot_gap + dot_r * 2
        else:
            total_w = tsw

        start_x = pcx - total_w // 2
        # 文字
        ts_rect = ts.get_rect(midleft=(start_x, ty2))
        self.screen.blit(ts, ts_rect)

        # 棋子指示器（在文字右侧，垂直居中于文字）
        if show_dot and dot_color:
            dot_cx = start_x + tsw + dot_gap + dot_r
            dot_cy = ty2
            # 投影
            pygame.draw.circle(self.screen, (165, 155, 145),
                               (dot_cx + 2, dot_cy + 2), dot_r)
            # 棋子
            pygame.draw.circle(self.screen, dot_color, (dot_cx, dot_cy), dot_r)
            # 高光
            hc = (min(255, dot_color[0] + 130),
                  min(255, dot_color[1] + 130),
                  min(255, dot_color[2] + 130))
            pygame.draw.circle(self.screen, hc, (dot_cx - 3, dot_cy - 3), 3)
            # 白子描边
            if dot_color != COLOR_BLACK:
                pygame.draw.circle(self.screen, (155, 155, 155),
                                   (dot_cx, dot_cy), dot_r, 1)

        sep2_y = ty2 + 26
        self._draw_sep(px + 16, sep2_y, PANEL_WIDTH - 32)

        # 棋子统计（左侧留白居中，布局紧凑）
        bc = sum(row.count(1) for row in self.board)
        wc = sum(row.count(2) for row in self.board)
        sy = sep2_y + 16

        # 统计区域水平居中
        stat_pairs = [
            (COLOR_BLACK, bc, (80, 80, 80), False),   # 黑子
            (COLOR_WHITE, wc, (155, 155, 155), True),  # 白子
        ]
        stat_start_y = sy
        for i, (sc, cnt, hl_c, needs_border) in enumerate(stat_pairs):
            ry = stat_start_y + i * 28
            # 小棋子
            sr = 7
            scx = px + 34
            scy = ry + 10
            pygame.draw.circle(self.screen, (165, 155, 145),
                               (scx + 1, scy + 2), sr)
            pygame.draw.circle(self.screen, sc, (scx, scy), sr)
            pygame.draw.circle(self.screen, hl_c, (scx - 2, scy - 2), 2)
            if needs_border:
                pygame.draw.circle(self.screen, (155, 155, 155),
                                   (scx, scy), sr, 1)
            # 数字
            st = self.font_normal.render(f"× {cnt}", True, COLOR_TEXT)
            self.screen.blit(st, (scx + 14, ry + 2))

        sep3_y = stat_start_y + 2 * 28 + 14
        self._draw_sep(px + 16, sep3_y, PANEL_WIDTH - 32)

        # Toast（面板底部区域，不超出边框）
        if self.toast_timer > 0:
            self.toast_timer -= 1
            msg = self.toast_message
            tc2 = (195, 95, 55)
            toast = self.font_small.render(msg, True, tc2)
            toast_y = sep3_y + 14
            trt = toast.get_rect(center=(pcx, toast_y + 10))
            if self.toast_timer < 30:
                ratio = self.toast_timer / 30
                fade = pygame.Surface(toast.get_size(), pygame.SRCALPHA)
                fade.fill((*COLOR_PANEL_BG, int(255 * (1 - ratio))))
                toast.blit(fade, (0, 0), special_flags=pygame.BLEND_RGBA_MULT)
            self.screen.blit(toast, trt)

    def _draw_sep(self, x, y, w, color=None, thickness=1):
        if color is None:
            color = (195, 180, 155)
        pygame.draw.line(self.screen, color, (x, y), (x + w, y), thickness)

    # ==================== 绘制：按钮 ====================

    def get_btn_colors(self, btn_id, hovered):
        """返回 (fill, border, text) 颜色。"""
        if btn_id == "mode":
            fill = BTN_COLOR_MODE_HOVER if hovered else BTN_COLOR_MODE
            border = (95, 115, 132)
        elif btn_id == "quit":
            fill = BTN_COLOR_DANGER_HOVER if hovered else BTN_COLOR_DANGER
            border = (150, 75, 65)
        elif btn_id == "undo":
            fill = BTN_COLOR_UNDO_HOVER if hovered else BTN_COLOR_UNDO
            border = (120, 100, 72)
        else:
            fill = BTN_COLOR_PRIMARY_HOVER if hovered else BTN_COLOR_PRIMARY
            border = (135, 105, 68)
        text = BTN_TEXT_COLOR
        return fill, border, text

    def draw_buttons(self):
        px = PANEL_LEFT
        pcx = PANEL_LEFT + PANEL_WIDTH // 2

        # "操作" 标题放在按钮区域上方
        first_btn_top = self.buttons[0]["rect"].top
        bty = first_btn_top - 28
        bt = self.font_medium.render("操作", True, COLOR_TEXT)
        btr = bt.get_rect(center=(pcx, bty))
        self.screen.blit(bt, btr)
        self._draw_sep(px + 16, bty + 18, PANEL_WIDTH - 32)

        for btn in self.buttons:
            br = btn["rect"]
            hovered = (self.hovered_btn == btn["id"])
            fill, border, text = self.get_btn_colors(btn["id"], hovered)

            # 阴影
            sr = br.copy()
            sr.x += 2
            sr.y += 3
            pygame.draw.rect(self.screen, (145, 130, 105),
                             sr, border_radius=BTN_RADIUS)

            # 主体
            pygame.draw.rect(self.screen, fill, br, border_radius=BTN_RADIUS)
            pygame.draw.rect(self.screen, border, br, 1, border_radius=BTN_RADIUS)

            # 悬浮高光（使用 SRCALPHA 表面实现半透明效果）
            if hovered:
                hl = br.inflate(-14, -br.height + 8)
                hl.top = br.top + 3
                hl_surf = pygame.Surface(hl.size, pygame.SRCALPHA)
                hl_surf.fill((255, 255, 255, 50))
                self.screen.blit(hl_surf, hl.topleft)
                ts2 = self.font_normal.render(btn["text"], True, (255, 255, 252))
            else:
                ts2 = self.font_normal.render(btn["text"], True, text)
            tr2 = ts2.get_rect(center=br.center)
            self.screen.blit(ts2, tr2)

    # ==================== 事件处理 ====================

    def handle_event(self, event):
        if self.show_home:
            self._handle_home_event(event)
            return

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_r:
                self.ai_pending = False
                self.reset_game()
            elif event.key == pygame.K_z and pygame.key.get_mods() & pygame.KMOD_CTRL:
                self.ai_pending = False
                if self.game_mode == 1:
                    self.undo_move()
                    self.undo_move()
                else:
                    self.undo_move()
            elif event.key == pygame.K_u:
                self.ai_pending = False
                if self.game_mode == 1:
                    self.undo_move()
                    self.undo_move()
                else:
                    self.undo_move()
            elif event.key == pygame.K_m:
                self.toggle_mode()
            elif event.key == pygame.K_ESCAPE:
                self.exit_flag = True

        elif event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
            mx, my = event.pos
            btn = self._get_btn_under_mouse(mx, my)
            if btn:
                self._handle_btn_click(btn["id"])
                return
            if not self.game_over:
                if self.game_mode == 1 and self.current_player == 2:
                    return
                pos = self.screen_to_board(mx, my)
                if pos and self.place_stone(*pos):
                    if self.game_mode == 1 and not self.game_over:
                        self.ai_take_turn()

        elif event.type == pygame.MOUSEMOTION:
            mx, my = event.pos
            btn = self._get_btn_under_mouse(mx, my)
            self.hovered_btn = btn["id"] if btn else None
            self.hover_pos = self.screen_to_board(mx, my)

    def _handle_home_event(self, event):
        """处理首页（模式选择）事件。"""
        if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
            mx, my = event.pos
            for btn in self.home_buttons:
                if btn["rect"].collidepoint(mx, my):
                    if btn["id"] == "pvp":
                        self.game_mode = 0
                    elif btn["id"] == "pve":
                        self.game_mode = 1
                    self.show_home = False
                    self.reset_game()
                    return

        elif event.type == pygame.MOUSEMOTION:
            mx, my = event.pos
            for btn in self.home_buttons:
                if btn["rect"].collidepoint(mx, my):
                    self.hovered_btn = btn["id"]
                    return
            self.hovered_btn = None

    # ==================== 主循环 ====================

    def run(self):
        self.exit_flag = False
        while not self.exit_flag:
            self.frame_count += 1

            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    self.exit_flag = True
                else:
                    self.handle_event(event)

            # AI 延迟落子（仅在游戏中生效）
            if not self.show_home and self.ai_pending and not self.game_over:
                self.ai_timer -= 1
                if self.ai_timer <= 0:
                    self.ai_pending = False
                    row, col = self.ai_move_pos
                    self.ai_move_pos = None
                    if self.board[row][col] == 0:
                        self.place_stone(row, col)

            # 渲染
            if self.show_home:
                self.draw_home()
            else:
                self.draw_board()
                self.draw_stones()
                self.draw_info()
                self.draw_buttons()
                self.draw_victory_banner()

            pygame.display.flip()
            self.clock.tick(60)

        self.quit_game()

    def quit_game(self):
        pygame.quit()
        sys.exit()


# ==================== 入口 ====================

if __name__ == "__main__":
    GobangGame().run()
