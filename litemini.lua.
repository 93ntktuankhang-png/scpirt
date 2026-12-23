-- LiteMini AA Full Merged (Delta Safe)
if not game:IsLoaded() then game.Loaded:Wait() end

local Players = game:GetService("Players")
local RS = game:GetService("RunService")
local Rep = game:GetService("ReplicatedStorage")
local SG = game:GetService("StarterGui")
local TS = game:GetService("TweenService")
local H = game:GetService("HttpService")

local lp = Players.LocalPlayer
if not lp then
	Players:GetPropertyChangedSignal("LocalPlayer"):Wait()
	lp = Players.LocalPlayer
end
local pg = lp:WaitForChild("PlayerGui", 30)
if not pg then return end

local THEME_FILE = "lite_aa_theme.txt"
local INV_FILE = "lite_aa_" .. lp.UserId .. ".json"
local RAW_URL = "https://raw.githubusercontent.com/93ntktuankhang-png/scpirt/main/litemini.lua"

local function fnGet(name)
	local f = getfenv and getfenv()[name]
	if type(f) == "function" then return f end
	if type(getgenv) == "function" then
		local g = getgenv()
		if g and type(g[name]) == "function" then return g[name] end
	end
	return _G and type(_G[name]) == "function" and _G[name] or nil
end

local function notify(msg)
	pcall(function()
		SG:SetCore("SendNotification", {Title = "LiteMini", Text = tostring(msg), Duration = 10})
	end)
end

local function setFpsCap(n)
	local capFn = fnGet("setfpscap")
	if capFn then pcall(capFn, n) end
end

local function getGuiParent()
	local gethuiFn = fnGet("gethui")
	if gethuiFn then
		local okH, h = pcall(gethuiFn)
		if okH and typeof(h) == "Instance" then return h end
	end
	return pg
end

local function readSavedTheme()
	if type(getgenv) == "function" and type(getgenv().LITE_THEME) == "string" then
		return getgenv().LITE_THEME:lower()
	end
	local isf, rf = fnGet("isfile"), fnGet("readfile")
	if isf and rf then
		local okR, raw = pcall(function()
			if isf(THEME_FILE) then return rf(THEME_FILE) end
		end)
		if okR and type(raw) == "string" and raw ~= "" then
			return raw:gsub("%s+", ""):lower()
		end
	end
	return "pixel"
end

local function saveTheme(name)
	if type(getgenv) == "function" then getgenv().LITE_THEME = name end
	local wf = fnGet("writefile")
	if wf then pcall(wf, THEME_FILE, name) end
end

local function getQueueFn()
	local q = fnGet("queue_on_teleport") or fnGet("queueonteleport")
	if q then return q end
	if syn and type(syn.queue_on_teleport) == "function" then return syn.queue_on_teleport end
	return nil
end

local queueArmed = false
local function armAutoExecOnce()
	if queueArmed then return true end
	local q = getQueueFn()
	if not q then return false end
	local okQ = pcall(q, ('loadstring(game:HttpGet(%q))()'):format(RAW_URL))
	if okQ then queueArmed = true end
	return okQ
end

local ok, err = pcall(function()
	local parent = getGuiParent()
	local old = parent:FindFirstChild("LiteMini")
	if old then old:Destroy() end

	local W = "wiki-media.bloxodes.com/3183403065/items/"
	local EXTRA_ICONS = {
		["Luck Potion"] = "luck-potion-dcef62968b759795.webp",
		["Divine Wish"] = "divine-wish-02dc8b67e022d713.webp",
		["Key (Heavenly Invasion)"] = "key-heavenly-invasion-d6337937dfea75b2.webp",
		["Shiny Key (Heavenly Invasion)"] = "shiny-key-heavenly-invasion-7d154329c52117a5.webp",
		["Key (Cursed Parade)"] = "key-cursed-parade-5c4982faa28eb52f.webp",
		["Shiny Key (Cursed Parade)"] = "shiny-key-cursed-parade-5c4982faa28eb52f.webp",
		["Key (Cursed Womb)"] = "key-cursed-womb-f877abc43c54c0ff.webp",
		["Key (The Fire)"] = "key-the-fire-bbe58390e236b9a7.webp",
		["Dungeon Run Key"] = "dungeon-run-key-609b2e101946478f.png",
	}

	local HERO_COLORS = {
		["Star Remnant"] = Color3.fromRGB(201, 154, 46),
		["Trait Reroll Token"] = Color3.fromRGB(123, 82, 201),
		["Summer Pearls"] = Color3.fromRGB(31, 157, 154),
	}

	local CATS = {
		{title = "TRAIT REROLL", color = Color3.fromRGB(190, 140, 255), items = {}},
		{title = "SUMMER 2026", color = Color3.fromRGB(80, 230, 220), items = {
			{"Sunny Star", "🌞"}, {"Phoenix Belt", "🪶"}, {"Raijin Drums", "🥁"},
			{"Staff of Explosions", "💥"}, {"Captain's Hat", "🧢"}, {"Crusader Sword", "⚔️"},
			{"Lotus Scepter", "🪷"}, {"Arcane Igniter", "🔥"}, {"Wordy Book", "📖"},
			{"Fractured Cubes", "🧊"},
		}},
		{title = "STAT & VE", color = Color3.fromRGB(255, 130, 200), items = {
			{"Stat Cube", "🎲", "stat-cube-b2c7c733f746a54d"},
			{"Perfect Stat Cube", "💠", "perfect-stat-cube-93bf4c890f34a84b"},
			{"Summon Ticket", "🎟️", "summon-ticket-7a9033cc7b930b47"},
			{"Luck Potion", "🍀"}, {"Divine Wish", "🙏"},
		}},
		{title = "STAR FRUIT", color = Color3.fromRGB(255, 190, 70), items = {
			{"Star Fruit", "⭐", "star-fruit-c428a53d1b3ebe25"},
			{"Star Fruit (Rainbow)", "🌈", "star-fruit-rainbow-dd0d0b924bdcd298"},
			{"Star Fruit (Green)", "🍏", "star-fruit-green-6d2f5aabf155c715"},
			{"Star Fruit (Red)", "🍎", "star-fruit-red-9bdf7220d0c5e9d"},
			{"Star Fruit (Blue)", "🫐", "star-fruit-blue-9e1416d12980c3ef"},
			{"Star Fruit (Pink)", "🌸", "star-fruit-pink-68fbcb302c51bff3"},
		}},
		{title = "SHARD", color = Color3.fromRGB(100, 200, 255), items = {
			{"Tailed Beast Shard", "🦊", "tailed-beast-shard-eec3407ecb9a19b8"},
			{"Path Shard", "🌀", "path-shard-54b5a50c207a1dd7"},
			{"Blazing Shard", "🔥", "blazing-shard-41c35cabcd0e162c"},
			{"Power Cell", "🔋", "power-cell-f9a5e5f87005e713"},
			{"Cursed Shard", "👻", "cursed-shard-aa473a4e68026eef"},
		}},
		{title = "KEYS", color = Color3.fromRGB(255, 230, 90), items = {
			{"Key (Heavenly Invasion)", "🗝️"}, {"Shiny Key (Heavenly Invasion)", "✨"},
			{"Key (Cursed Parade)", "🗝️"}, {"Shiny Key (Cursed Parade)", "✨"},
			{"Key (Cursed Womb)", "🔑"}, {"Key (The Fire)", "🔑"},
			{"Dungeon Run Key", "🏰"},
		}},
		{title = "DROPS", color = Color3.fromRGB(150, 255, 160), items = {}},
	}

	local THEMES = {
		pixel = {
			label = "8-BIT", bg = Color3.fromRGB(14, 12, 24), panel = Color3.fromRGB(21, 18, 43),
			card = Color3.fromRGB(33, 29, 63), accent = Color3.fromRGB(140, 152, 255),
			accent2 = Color3.fromRGB(124, 255, 138), muted = Color3.fromRGB(185, 182, 220),
			font = Enum.Font.Arcade, radius = 8, stroke = 2,
			btnBg = Color3.fromRGB(140, 152, 255), btnText = Color3.fromRGB(18, 16, 36),
		},
		gta6 = {
			label = "GTA 6", bg = Color3.fromRGB(11, 8, 22), panel = Color3.fromRGB(20, 14, 38),
			card = Color3.fromRGB(33, 22, 60), accent = Color3.fromRGB(255, 79, 179),
			accent2 = Color3.fromRGB(56, 242, 255), muted = Color3.fromRGB(186, 176, 218),
			font = Enum.Font.GothamBlack, radius = 12, stroke = 1.6,
			btnBg = Color3.fromRGB(255, 79, 179), btnText = Color3.fromRGB(14, 9, 26),
		},
		lite = {
			label = "LITE", bg = Color3.fromRGB(9, 9, 16), panel = Color3.fromRGB(20, 20, 32),
			card = Color3.fromRGB(32, 32, 50), accent = Color3.fromRGB(255, 170, 215),
			accent2 = Color3.fromRGB(120, 255, 160), muted = Color3.fromRGB(165, 165, 190),
			font = Enum.Font.GothamBold, radius = 14, stroke = 1.2,
			btnBg = Color3.fromRGB(255, 170, 215), btnText = Color3.fromRGB(45, 15, 40),
		},
	}

	local order = {"pixel", "gta6", "lite"}
	local tKey = readSavedTheme()
	if not THEMES[tKey] then tKey = "pixel" end

	local function norm(s) return (tostring(s):lower():gsub("[^%w]", "")) end
	local wanted = {}
	for ci, c in ipairs(CATS) do
		for i, it in ipairs(c.items) do
			wanted[norm(it[1])] = {cat = ci, order = i, name = it[1], emoji = it[2], img = it[3]}
		end
	end

	local PINNED = {
		{key = "@remnant", name = "Star Remnant", emoji = "🌟", img = "star-remnant-4338ce0a5deaac2c", match = {"starremnant"}},
		{key = "@token", name = "Trait Reroll Token", emoji = "🔮", match = {"traitreroll", "rerolltoken", "traittoken"}},
		{key = "@pearl", cat = 2, name = "Summer Pearls", emoji = "🦪", match = {"summerpearl"}},
	}

	local function new(class, props)
		local o = Instance.new(class)
		for k, v in pairs(props) do
			if k ~= "Parent" then o[k] = v end
		end
		o.Parent = props.Parent
		return o
	end

	local gui = new("ScreenGui", {
		Name = "LiteMini", ResetOnSpawn = false, IgnoreGuiInset = true,
		DisplayOrder = 999999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = parent,
	})

	local black = new("Frame", {
		Size = UDim2.fromScale(1, 1), BorderSizePixel = 0, Visible = false, ZIndex = 1, Parent = gui,
	})
	local panel = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 44),
		Size = UDim2.new(1, -32, 1, -124), BorderSizePixel = 0, Parent = black,
	})
	new("UISizeConstraint", {MaxSize = Vector2.new(720, math.huge), Parent = panel})
	local panelCorner = new("UICorner", {Parent = panel})
	local panelStroke = new("UIStroke", {ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = panel})
	local accentBar = new("Frame", {Size = UDim2.new(1, 0, 0, 4), BorderSizePixel = 0, Parent = panel})

	local titleLbl = new("TextLabel", {
		Position = UDim2.new(0, 16, 0, 14), Size = UDim2.new(1, -152, 0, 26),
		BackgroundTransparency = 1, Text = "ANIME ADVENTURES", TextSize = 14,
		TextXAlignment = Enum.TextXAlignment.Left, Parent = panel,
	})
	local themeBtn = new("TextButton", {
		AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -16, 0, 14),
		Size = UDim2.new(0, 118, 0, 28), BorderSizePixel = 0, TextSize = 9, Parent = panel,
	})
	local themeCorner = new("UICorner", {CornerRadius = UDim.new(0, 6), Parent = themeBtn})

	local bar = new("Frame", {
		Position = UDim2.new(0, 16, 0, 48), Size = UDim2.new(1, -32, 0, 26),
		BackgroundTransparency = 1, Parent = panel,
	})
	new("UIListLayout", {FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 8), Parent = bar})

	local function pill(orderIdx, color)
		local t = new("TextLabel", {
			LayoutOrder = orderIdx, Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X,
			BorderSizePixel = 0, TextSize = 9, TextColor3 = color, Text = "", Parent = bar,
		})
		new("UIPadding", {PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10), Parent = t})
		new("UICorner", {CornerRadius = UDim.new(0, 6), Parent = t})
		return t
	end
	local fpsPill = pill(1, Color3.fromRGB(120, 255, 160)); fpsPill.Text = "FPS: ..."
	local lvlPill = pill(2, Color3.fromRGB(140, 210, 255)); lvlPill.Visible = false
	local moneyPill = pill(3, Color3.fromRGB(255, 230, 140)); moneyPill.Visible = false

	local scroll = new("ScrollingFrame", {
		BackgroundTransparency = 1, BorderSizePixel = 0, Position = UDim2.new(0, 14, 0, 84),
		Size = UDim2.new(1, -28, 1, -94), CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 3, Parent = panel,
	})
	new("UIListLayout", {SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, 8), Parent = scroll})

	local hero = new("Frame", {
		LayoutOrder = -1, Size = UDim2.new(1, -6, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = scroll,
	})
	new("UIListLayout", {SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, 5), Parent = hero})

	local statusLbl = new("TextLabel", {
		LayoutOrder = 0, Size = UDim2.new(1, -6, 0, 34), BackgroundTransparency = 1,
		Text = "LOADING ITEMS...", TextSize = 10, TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left, Parent = scroll,
	})

	local sections, secLabels = {}, {}
	for ci, c in ipairs(CATS) do
		local holder = new("Frame", {
			LayoutOrder = ci, BackgroundTransparency = 1, Size = UDim2.new(1, -6, 0, 0),
			AutomaticSize = Enum.AutomaticSize.Y, Visible = false, Parent = scroll,
		})
		new("UIListLayout", {SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, 5), Parent = holder})
		local lbl = new("TextLabel", {
			Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1,
			Text = c.title, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left,
			TextColor3 = c.color, Parent = holder,
		})
		table.insert(secLabels, lbl)
		local list = new("Frame", {
			BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
			AutomaticSize = Enum.AutomaticSize.Y, Parent = holder,
		})
		new("UIGridLayout", {CellSize = UDim2.new(1, 0, 0, 44), CellPadding = UDim2.new(0, 0, 0, 5), Parent = list})
		sections[ci] = {holder = holder, grid = list, color = c.color}
	end

	local function loadImageUrl(urlPath, image)
		local gca, wf, isf = fnGet("getcustomasset"), fnGet("writefile"), fnGet("isfile")
		if not (gca and wf and isf) then return end
		task.spawn(function()
			pcall(function()
				local path = "lite_aa_img_" .. urlPath:gsub("[^%w_]", "_") .. ".png"
				if not isf(path) then
					local data = game:HttpGet("https://images.weserv.nl/?url=" .. W .. urlPath .. "&output=png&w=96")
					if data and data:sub(2, 4) == "PNG" then wf(path, data) end
				end
				if isf(path) then
					image.Image = gca(path)
					image.BackgroundTransparency = 0
				end
			end)
		end)
	end

	local cards = {}
	local function card(id, info)
		if cards[id] then return cards[id] end
		local t = THEMES[tKey]
		local big = id:sub(1, 1) == "@"
		local color = HERO_COLORS[info.name] or (big and Color3.fromRGB(190, 140, 255) or sections[info.cat].color)
		local f = new("Frame", {
			LayoutOrder = info.order, Size = UDim2.new(1, 0, 0, 44),
			BackgroundColor3 = t.card, BorderSizePixel = 0,
			Parent = big and hero or sections[info.cat].grid,
		})
		new("UICorner", {CornerRadius = UDim.new(0, t.radius), Parent = f})
		new("UIStroke", {Color = color, Transparency = 0.65, Thickness = 1, Parent = f})

		local emoji = new("TextLabel", {
			AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 5, 0.5, 0), Size = UDim2.new(0, 34, 0, 34),
			BackgroundColor3 = t.card:Lerp(color, 0.5), Text = info.emoji, TextSize = 20,
			TextColor3 = Color3.new(1, 1, 1), Parent = f,
		})
		new("UICorner", {CornerRadius = UDim.new(0, 6), Parent = emoji})

		local image = new("ImageLabel", {
			AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 5, 0.5, 0), Size = UDim2.new(0, 34, 0, 34),
			BackgroundTransparency = 1, ScaleType = Enum.ScaleType.Fit, Parent = f,
		})
		new("UICorner", {CornerRadius = UDim.new(0, 6), Parent = image})
		local file = EXTRA_ICONS[info.name] or (info.img and (info.img .. ".webp"))
		if file then loadImageUrl(file, image) end

		local nameLbl = new("TextLabel", {
			Position = UDim2.new(0, 48, 0, 0), Size = UDim2.new(1, -172, 1, 0), BackgroundTransparency = 1,
			Text = info.name, TextSize = 10, TextTruncate = Enum.TextTruncate.AtEnd,
			TextXAlignment = Enum.TextXAlignment.Left, TextColor3 = Color3.new(1, 1, 1), Font = t.font, Parent = f,
		})
		local amount = new("TextLabel", {
			Position = UDim2.new(1, -124, 0, 0), Size = UDim2.new(0, 114, 1, 0), BackgroundTransparency = 1,
			Text = "", TextSize = 11, RichText = true, TextXAlignment = Enum.TextXAlignment.Right,
			TextColor3 = Color3.new(1, 1, 1), Font = t.font, Parent = f,
		})
		cards[id] = {frame = f, amount = amount, nameLbl = nameLbl}
		return cards[id]
	end

	-- Ẩn người chơi khác
	local savedPlayerState, hiddenPlayersActive = {}, false
	local function setCharacterHidden(char, hide)
		if not char then return end
		for _, d in ipairs(char:GetDescendants()) do
			pcall(function()
				if hide then
					if d:IsA("BasePart") or d:IsA("Decal") then
						if savedPlayerState[d] == nil then savedPlayerState[d] = d.LocalTransparencyModifier end
						d.LocalTransparencyModifier = 1
					elseif d:IsA("BillboardGui") or d:IsA("SurfaceGui") then
						if savedPlayerState[d] == nil then savedPlayerState[d] = d.Enabled end
						d.Enabled = false
					end
				elseif savedPlayerState[d] ~= nil then
					if d:IsA("BasePart") or d:IsA("Decal") then d.LocalTransparencyModifier = savedPlayerState[d]
					elseif d:IsA("BillboardGui") or d:IsA("SurfaceGui") then d.Enabled = savedPlayerState[d] end
					savedPlayerState[d] = nil
				end
			end)
		end
	end
	local function applyOtherPlayersHidden(hide)
		hiddenPlayersActive = hide
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= lp and plr.Character then setCharacterHidden(plr.Character, hide) end
		end
	end
	Players.PlayerAdded:Connect(function(plr)
		if plr == lp then return end
		plr.CharacterAdded:Connect(function(char)
			if hiddenPlayersActive then task.defer(setCharacterHidden, char, true) end
		end)
	end)

	-- Ẩn/hiện game + FPS 1
	local SHOWN_POS, HIDDEN_POS = UDim2.new(0, 84, 0.4, 0), UDim2.new(0.5, 0, 1, -40)
	local btn = new("TextButton", {
		Size = UDim2.new(0, 148, 0, 44), AnchorPoint = Vector2.new(0.5, 0.5), Position = SHOWN_POS,
		Text = "HIDE GAME", TextSize = 10, AutoButtonColor = false, ZIndex = 3, Parent = gui,
	})
	local btnCorner = new("UICorner", {Parent = btn})
	local cover = new("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ZIndex = 2, Parent = gui,
	})

	local hidden, busy = false, false
	local function hideGui(x)
		if x:IsA("ScreenGui") and x ~= gui and x.Enabled then
			x:SetAttribute("LiteHidden", true)
			x.Enabled = false
		end
	end
	local function hideAll() for _, x in ipairs(pg:GetChildren()) do hideGui(x) end end
	local function showAll()
		for _, x in ipairs(pg:GetChildren()) do
			if x:GetAttribute("LiteHidden") then
				x:SetAttribute("LiteHidden", nil)
				x.Enabled = true
			end
		end
	end

	local function applyTheme(name)
		tKey = THEMES[name] and name or "pixel"
		local t = THEMES[tKey]
		saveTheme(tKey)
		black.BackgroundColor3 = t.bg; cover.BackgroundColor3 = t.bg
		panel.BackgroundColor3 = t.panel; panelCorner.CornerRadius = UDim.new(0, t.radius)
		panelStroke.Color = t.accent; panelStroke.Thickness = t.stroke
		accentBar.BackgroundColor3 = t.accent2
		titleLbl.TextColor3 = t.accent2; titleLbl.Font = t.font
		themeBtn.Text = "THEME: " .. t.label; themeBtn.BackgroundColor3 = t.card; themeBtn.TextColor3 = t.accent2; themeBtn.Font = t.font
		btn.BackgroundColor3 = t.btnBg; btn.TextColor3 = t.btnText; btnCorner.CornerRadius = UDim.new(0, t.radius); btn.Font = t.font
		statusLbl.TextColor3 = t.muted; statusLbl.Font = t.font
		fpsPill.BackgroundColor3 = t.card; fpsPill.Font = t.font
		lvlPill.BackgroundColor3 = t.card; lvlPill.Font = t.font
		moneyPill.BackgroundColor3 = t.card; moneyPill.Font = t.font
		for _, lbl in ipairs(secLabels) do lbl.Font = t.font end
		for _, c in pairs(cards) do c.frame.BackgroundColor3 = t.card; c.nameLbl.Font = t.font; c.amount.Font = t.font end
	end

	themeBtn.Activated:Connect(function()
		local idx = 1
		for i, k in ipairs(order) do if k == tKey then idx = (i % #order) + 1 break end end
		applyTheme(order[idx])
	end)
	applyTheme(tKey)

	local function setHidden(s)
		if busy then return end
		busy = true
		setFpsCap(60)
		cover.Visible = true
		TS:Create(cover, TweenInfo.new(0.14), {BackgroundTransparency = 0}):Play()
		task.wait(0.14)
		hidden = s; black.Visible = s
		btn.Text = s and "SHOW GAME" or "HIDE GAME"
		btn.Position = s and HIDDEN_POS or SHOWN_POS
		pcall(function() RS:Set3dRenderingEnabled(not s) end)
		pcall(function() SG:SetCoreGuiEnabled(Enum.CoreGuiType.All, not s) end)
		applyOtherPlayersHidden(s)
		if s then hideAll() else showAll() end
		TS:Create(cover, TweenInfo.new(0.16), {BackgroundTransparency = 1}):Play()
		task.wait(0.16)
		cover.Visible = false; busy = false
		setFpsCap(s and 1 or 60)
	end

	btn.Activated:Connect(function() setHidden(not hidden) end)
	pg.ChildAdded:Connect(function(x) if hidden and gui.Parent then hideGui(x) end end)
	task.spawn(setHidden, true)

	-- Đọc kho đồ & stats
	local frames, svc, names, units, base, lastErr = 0
	RS.Heartbeat:Connect(function() frames += 1 end)
	local isf, rf, wf = fnGet("isfile"), fnGet("readfile"), fnGet("writefile")
	if isf and rf then
		pcall(function()
			if isf(INV_FILE) then
				local d = H:JSONDecode(rf(INV_FILE))
				if os.time() - (d.t or 0) < 43200 then base = d.items end
			end
		end)
	end

	local function readInv()
		if not svc then
			local sid = fnGet("setthreadidentity")
			if sid then pcall(sid, 2) end
			local good, e = pcall(function()
				svc = require(Rep.src.Loader).load_client_service(script, "ItemInventoryServiceClient")
			end)
			pcall(function() names = require(Rep.src.Data.Items) end)
			pcall(function() units = require(Rep.src.Data.Units) end)
			if sid then pcall(sid, 8) end
			if not good then lastErr = e end
		end
		local data = svc and svc.session and svc.session.inventory and svc.session.inventory.inventory_profile_data
		if not data then return {} end
		local count = {}
		for id, n in pairs(data.normal_items or {}) do count[id] = n end
		for _, it in pairs(data.unique_items or {}) do count[it.item_id] = (count[it.item_id] or 0) + 1 end
		return count
	end

	local function getLv()
		for _, fname in ipairs({"leaderstats", "_stats"}) do
			local f = lp:FindFirstChild(fname)
			if f then
				for _, v in ipairs(f:GetDescendants()) do
					if v:IsA("ValueBase") then
						local n = v.Name:lower()
						if n == "level" or n == "lvl" or n:find("level", 1, true) then return tostring(v.Value) end
					end
				end
			end
		end
	end

	task.spawn(function()
		local last = os.clock()
		while gui.Parent do
			task.wait(2)
			local now = os.clock()
			fpsPill.Text = "FPS: " .. math.floor(frames / math.max(now - last, 0.001) + 0.5)
			frames = 0; last = now

			local lv = getLv()
			if lv then lvlPill.Text = "LV: " .. lv; lvlPill.Visible = true else lvlPill.Visible = false end

			local stats = lp:FindFirstChild("_stats")
			if stats then
				local parts = {}
				local gem, gold = stats:FindFirstChild("gem_amount"), stats:FindFirstChild("gold_amount")
				if gem then table.insert(parts, "GEMS: " .. tostring(gem.Value)) end
				if gold then table.insert(parts, "GOLD: " .. tostring(gold.Value)) end
				moneyPill.Text = table.concat(parts, "  ")
				moneyPill.Visible = #parts > 0
			end

			local good, count = pcall(readInv)
			if good and count and next(count) then
				base = base or count
				if wf then pcall(wf, INV_FILE, H:JSONEncode({t = os.time(), items = base})) end
				local seen, used = {}, {}
				for id, n in pairs(count) do
					local name = id
					pcall(function() name = names[id].name or id end)
					local isUnit = units and units[id] ~= nil
					local info = wanted[norm(name)] or wanted[norm(id)]
					local add = n - (base[id] or 0)
					if not info and add > 0 and names and names[id] and not isUnit then
						info = {cat = #CATS, order = 1, name = tostring(name), emoji = "🎁"}
					end
					if info and not isUnit and n > 0 then
						local c = card(id, info)
						c.amount.Text = "x" .. n .. (add > 0 and ' <font color="#7CFF8A">(+' .. add .. ")</font>" or "")
						c.frame.Visible = true
						seen[id] = true; used[info.cat] = true
					end
				end
				for id, c in pairs(cards) do
					if not seen[id] and id:sub(1, 1) ~= "@" then c.frame.Visible = false end
				end
				for ci, s in ipairs(sections) do s.holder.Visible = used[ci] == true end
				statusLbl.Visible = next(seen) == nil
				statusLbl.Text = "NO IMPORTANT ITEMS YET"
			else
				statusLbl.Visible = true
				statusLbl.Text = "READ ERROR: " .. tostring(lastErr or count)
			end
		end
	end)

	-- Giảm đồ họa nền
	task.spawn(function()
		local desc = workspace:GetDescendants()
		for i = 1, #desc do
			local o = desc[i]
			pcall(function()
				if o:IsA("BasePart") then o.Material = Enum.Material.SmoothPlastic; o.CastShadow = false
				elseif o:IsA("Decal") or o:IsA("Texture") then o.Transparency = 1
				elseif o:IsA("ParticleEmitter") or o:IsA("Trail") or o:IsA("Beam") then o.Enabled = false
				elseif o:IsA("Sound") then o.Volume = 0 end
			end)
			if i % 400 == 0 then task.wait() end
		end
		pcall(function() game:GetService("Lighting").GlobalShadows = false end)
		pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
	end)
end)

if ok then
	local armed = armAutoExecOnce()
	pcall(function()
		if lp.OnTeleport then
			lp.OnTeleport:Connect(function(st)
				if st == Enum.TeleportState.Started or st == Enum.TeleportState.InProgress then
					queueArmed = false
					armAutoExecOnce()
				end
			end)
		end
	end)
	notify(armed and "LiteMini READY (Auto-TP ON)" or "LiteMini READY")
else
	warn("[LiteMini]", err)
	notify("ERR: " .. tostring(err))
end
