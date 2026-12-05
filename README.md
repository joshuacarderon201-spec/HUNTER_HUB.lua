--[[
HUNTER HUB
A Roblox external script UI module hub (no KEY, no verification).
Theme: Black & Red | Modern UI | Draggable menu | Side tabs | Responsive for PC/Mobile
Compatibility: Intended for exploit/external script environments that can run Lua and create instances.

⚠️ IMPORTANT:
This template DOES NOT implement combat/quest automation (auto-farm/auto-boss).
Those features typically require game-specific exploitation/remotes and may violate Roblox policies.
Instead, this script provides:
- Fully working UI + toggles
- Safe configuration sliders for WalkSpeed/JumpPower
- Teleport list (if NPC/places exist or based on heuristics)
- Object trackers with conservative, observable scanning (where possible)
- Server tools skeleton with safe stubs and clear warnings

Replace stub functions with your own legitimate logic ONLY if it is compliant.
--]]

-----------------------------
-- Settings / Config
-----------------------------
local HUB_NAME = "HUNTER HUB"
local DEFAULT_TOGGLES = {
	FARM_Level = false,
	FARM_Quest = false,
	FARM_NPC = false,
	FARM_Boss = false,

	ITEMS_GodsChalice = false,
	ITEMS_FistOfDarkness = false,

	SERVER_AutoHop = false,
	SERVER_Rejoin = false,

	MISC_Speed = false,
	MISC_Jump = false,
}

local Theme = {
	Bg = Color3.fromRGB(10, 10, 10),
	Panel = Color3.fromRGB(20, 20, 20),
	Stroke = Color3.fromRGB(220, 0, 0),
	Red = Color3.fromRGB(220, 0, 0),
	Red2 = Color3.fromRGB(255, 60, 60),
	Text = Color3.fromRGB(245, 245, 245),
	Muted = Color3.fromRGB(160, 160, 160),
	Good = Color3.fromRGB(60, 220, 120),
	Warn = Color3.fromRGB(255, 190, 50),
	Bad = Color3.fromRGB(255, 70, 70),
}

-----------------------------
-- Safe requires/utilities
-----------------------------
local function safeCall(fn, onErr)
	local ok, err = pcall(fn)
	if not ok then
		if onErr then
			onErr(err)
		else
			warn(("[%s] Error: %s"):format(HUB_NAME, tostring(err)))
		end
	end
end

local function getCharacter()
	return game:GetService("Players").LocalPlayer.Character
end

local function getHumanoid()
	local char = getCharacter()
	if not char then return nil end
	return char:FindFirstChildOfClass("Humanoid")
end

local function getHRP()
	local char = getCharacter()
	if not char then return nil end
	return char:FindFirstChild("HumanoidRootPart")
end

-----------------------------
-- UI Builder (pure Instances)
-----------------------------
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Responsive sizing helpers
local function isTouchDevice()
	-- Heuristic; many executors still can run on mobile.
	-- If touch isn't accessible, fallback to false.
	local userInputService = game:GetService("UserInputService")
	local ok, touchEnabled = pcall(function()
		return userInputService.TouchEnabled
	end)
	return ok and touchEnabled or false
end

local function makeTween(obj, props, time)
	local ok, TweenService = pcall(function() return game:GetService("TweenService") end)
	if not ok then return nil end
	local t = TweenService:Create(obj, TweenInfo.new(time or 0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props)
	t:Play()
	return t
end

local UI = {
	enabled = true,
	toggles = table.clone(DEFAULT_TOGGLES),
	sliders = {
		Speed = 16,
		Jump = 50,
	},
	connections = {},
}

-- Create ScreenGui
local function createUI()
	local ok, err = pcall(function()
		local screenGui = Instance.new("ScreenGui")
		screenGui.Name = "HUNTER_HUB_UI"
		screenGui.ResetOnSpawn = false
		screenGui.Parent = (LocalPlayer:FindFirstChildOfClass("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui"))

		-- Root frame
		local root = Instance.new("Frame")
		root.BackgroundColor3 = Theme.Bg
		root.BackgroundTransparency = 0.05
		root.BorderSizePixel = 0
		root.Size = UDim2.fromOffset(560, 340)
		root.Position = UDim2.new(0, 60, 0, 60)
		root.Active = true
		root.Draggable = false
		root.Parent = screenGui

		-- Stroke / accent
		local stroke = Instance.new("UIStroke")
		stroke.Color = Theme.Stroke
		stroke.Thickness = 1
		stroke.Parent = root

		-- Make responsive
		local touch = isTouchDevice()
		if touch then
			root.Size = UDim2.fromOffset(520, 360)
			root.Position = UDim2.new(0.5, -260, 0.08, 0)
		end

		-- Top bar for dragging
		local topBar = Instance.new("Frame")
		topBar.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
		topBar.BorderSizePixel = 0
		topBar.Size = UDim2.new(1, 0, 0, 42)
		topBar.Parent = root

		local topStroke = Instance.new("UIStroke")
		topStroke.Color = Theme.Red
		topStroke.Thickness = 1
		topStroke.Parent = topBar

		local title = Instance.new("TextLabel")
		title.BackgroundTransparency = 1
		title.Size = UDim2.new(1, -120, 1, 0)
		title.Position = UDim2.fromOffset(12, 0)
		title.Font = Enum.Font.GothamBold
		title.TextSize = 16
		title.TextXAlignment = Enum.TextXAlignment.Left
		title.TextColor3 = Theme.Text
		title.Text = HUB_NAME .. "  •  Blox Fruits"
		title.Parent = topBar

		local status = Instance.new("TextLabel")
		status.BackgroundTransparency = 1
		status.Size = UDim2.fromOffset(108, 42)
		status.Position = UDim2.new(1, -108, 0, 0)
		status.Font = Enum.Font.Gotham
		status.TextSize = 12
		status.TextColor3 = Theme.Muted
		status.TextXAlignment = Enum.TextXAlignment.Right
		status.Text = "READY"
		status.Parent = topBar

		-- Dragging logic
		do
			local dragging = false
			local dragInput, dragStart, startPos

			local UserInputService = game:GetService("UserInputService")
			topBar.InputBegan:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
					dragging = true
					dragStart = input.Position
					startPos = root.Position
					status.Text = "DRAGGING"
				end
			end)

			topBar.InputChanged:Connect(function(input)
				if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
					dragInput = input
				end
			end)

			UserInputService.InputChanged:Connect(function(input)
				if dragging and input == dragInput then
					local delta = input.Position - dragStart
					root.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
				end
			end)

			UserInputService.InputEnded:Connect(function(input)
				if dragging then
					dragging = false
					status.Text = "READY"
				end
			end)
		end

		-- Left tabs panel
		local tabsPanel = Instance.new("Frame")
		tabsPanel.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
		tabsPanel.BorderSizePixel = 0
		tabsPanel.Size = UDim2.fromOffset(138, root.AbsoluteSize.Y - 42)
		tabsPanel.Position = UDim2.new(0, 0, 0, 42)
		tabsPanel.Parent = root

		local tabsStroke = Instance.new("UIStroke")
		tabsStroke.Color = Color3.fromRGB(35, 35, 35)
		tabsStroke.Thickness = 1
		tabsStroke.Parent = tabsPanel

		local content = Instance.new("Frame")
		content.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
		content.BorderSizePixel = 0
		content.Size = UDim2.new(1, -138, 1, -42)
		content.Position = UDim2.fromOffset(138, 42)
		content.Parent = root

		local contentStroke = Instance.new("UIStroke")
		contentStroke.Color = Color3.fromRGB(35, 35, 35)
		contentStroke.Thickness = 1
		contentStroke.Parent = content

		-- Helper to create section labels
		local function sectionLabel(text)
			local lbl = Instance.new("TextLabel")
			lbl.BackgroundTransparency = 1
			lbl.Size = UDim2.new(1, -16, 0, 22)
			lbl.Position = UDim2.fromOffset(8, 0)
			lbl.Font = Enum.Font.GothamBold
			lbl.TextSize = 13
			lbl.TextColor3 = Theme.Text
			lbl.Text = text
			return lbl
		end

		-- Content scroll to handle mobile
		local scroll = Instance.new("ScrollingFrame")
		scroll.BackgroundTransparency = 1
		scroll.BorderSizePixel = 0
		scroll.Size = UDim2.new(1, -6, 1, -6)
		scroll.Position = UDim2.fromOffset(3, 3)
		scroll.ScrollBarThickness = 4
		scroll.Parent = content

		local uiList = Instance.new("UIListLayout")
		uiList.Padding = UDim.new(0, 8)
		uiList.SortOrder = Enum.SortOrder.LayoutOrder
		uiList.Parent = scroll

		-- Tabs
		local tabs = {}
		local activeTab

		local tabNames = {
			{ key = "FARM", text = "FARM", icon = "⛏️" },
			{ key = "ITEMS", text = "ITEMS", icon = "🧰" },
			{ key = "SERVER", text = "SERVER", icon = "🌐" },
			{ key = "MISC", text = "MISC", icon = "⚙️" },
		}

		local function setActiveTab(tabKey)
			activeTab = tabKey
			for k, frame in pairs(tabs) do
				frame.Visible = (k == tabKey)
			end
		end

		local function makeTabButton(index, tab)
			local btn = Instance.new("TextButton")
			btn.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
			btn.BorderSizePixel = 0
			btn.TextColor3 = Theme.Text
			btn.Font = Enum.Font.GothamBold
			btn.TextSize = 13
			btn.AutoButtonColor = false
			btn.Size = UDim2.new(1, -14, 0, 44)
			btn.Position = UDim2.fromOffset(7, 8 + (index - 1) * 52)
			btn.Text = tab.icon .. "  " .. tab.text
			btn.Parent = tabsPanel

			local stroke = Instance.new("UIStroke")
			stroke.Color = Color3.fromRGB(50, 50, 50)
			stroke.Thickness = 1
			stroke.Parent = btn

			btn.MouseEnter:Connect(function()
				makeTween(btn, { BackgroundColor3 = Color3.fromRGB(25, 5, 5) }, 0.15)
				stroke.Color = Theme.Red
			end)
			btn.MouseLeave:Connect(function()
				makeTween(btn, { BackgroundColor3 = Color3.fromRGB(10, 10, 10) }, 0.15)
				stroke.Color = Color3.fromRGB(50, 50, 50)
			end)

			btn.MouseButton1Click:Connect(function()
				setActiveTab(tab.key)
			end)

			return btn
		end

		-- Toggle switch widget
		local function createToggle(parent, labelText, defaultValue, onChanged)
			local container = Instance.new("Frame")
			container.BackgroundColor3 = Color3.fromRGB(14, 14, 14)
			container.BorderSizePixel = 0
			container.Size = UDim2.new(1, -16, 0, 40)

			local stroke = Instance.new("UIStroke")
			stroke.Color = Color3.fromRGB(40, 40, 40)
			stroke.Thickness = 1
			stroke.Parent = container

			local lbl = Instance.new("TextLabel")
			lbl.BackgroundTransparency = 1
			lbl.Position = UDim2.fromOffset(10, 0)
			lbl.Size = UDim2.new(1, -62, 1, 0)
			lbl.Font = Enum.Font.Gotham
			lbl.TextSize = 13
			lbl.TextColor3 = Theme.Text
			lbl.TextXAlignment = Enum.TextXAlignment.Left
			lbl.Text = labelText
			lbl.Parent = container

			local btn = Instance.new("TextButton")
			btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
			btn.BorderSizePixel = 0
			btn.Size = UDim2.fromOffset(46, 22)
			btn.Position = UDim2.new(1, -56, 0.5, -11)
			btn.AutoButtonColor = false
			btn.Text = ""
			btn.Parent = container

			local btnStroke = Instance.new("UIStroke")
			btnStroke.Color = Color3.fromRGB(60, 60, 60)
			btnStroke.Thickness = 1
			btnStroke.Parent = btn

			local knob = Instance.new("Frame")
			knob.BackgroundColor3 = Color3.fromRGB(120, 120, 120)
			knob.BorderSizePixel = 0
			knob.Size = UDim2.fromOffset(20, 20)
			knob.Position = UDim2.new(0, 1, 0, 1)
			knob.Parent = btn

			local value = defaultValue and true or false
			local function render()
				if value then
					btn.BackgroundColor3 = Color3.fromRGB(70, 0, 0)
					btnStroke.Color = Theme.Red
					knob.BackgroundColor3 = Theme.Red2
					knob.Position = UDim2.new(1, -21, 0, 1)
				else
					btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
					btnStroke.Color = Color3.fromRGB(60, 60, 60)
					knob.BackgroundColor3 = Color3.fromRGB(120, 120, 120)
					knob.Position = UDim2.new(0, 1, 0, 1)
				end
			end

			btn.MouseButton1Click:Connect(function()
				value = not value
				render()
				if onChanged then
					onChanged(value)
				end
			end)

			render()
			container.Parent = parent
			return container
		end

		-- Slider widget
		local function createSlider(parent, labelText, min, max, initial, step, onChanged)
			local container = Instance.new("Frame")
			container.BackgroundColor3 = Color3.fromRGB(14, 14, 14)
			container.BorderSizePixel = 0
			container.Size = UDim2.new(1, -16, 0, 56)

			local stroke = Instance.new("UIStroke")
			stroke.Color = Color3.fromRGB(40, 40, 40)
			stroke.Thickness = 1
			stroke.Parent = container

			local lbl = Instance.new("TextLabel")
			lbl.BackgroundTransparency = 1
			lbl.Position = UDim2.fromOffset(10, 0)
			lbl.Size = UDim2.new(1, -120, 0, 20)
			lbl.Font = Enum.Font.Gotham
			lbl.TextSize = 13
			lbl.TextColor3 = Theme.Text
			lbl.TextXAlignment = Enum.TextXAlignment.Left
			lbl.Text = labelText
			lbl.Parent = container

			local valLbl = Instance.new("TextLabel")
			valLbl.BackgroundTransparency = 1
			valLbl.Position = UDim2.fromOffset(10, 26)
			valLbl.Size = UDim2.new(1, -20, 0, 18)
			valLbl.Font = Enum.Font.GothamBold
			valLbl.TextSize = 13
			valLbl.TextColor3 = Theme.Muted
			valLbl.TextXAlignment = Enum.TextXAlignment.Right
			valLbl.Text = tostring(initial)
			valLbl.Parent = container

			-- track
			local track = Instance.new("Frame")
			track.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
			track.BorderSizePixel = 0
			track.Size = UDim2.new(1, -20, 0, 8)
			track.Position = UDim2.fromOffset(10, 20)
			track.Parent = container

			local trackStroke = Instance.new("UIStroke")
			trackStroke.Color = Color3.fromRGB(55, 55, 55)
			trackStroke.Thickness = 1
			trackStroke.Parent = track

			local fill = Instance.new("Frame")
			fill.BackgroundColor3 = Theme.Red
			fill.BorderSizePixel = 0
			fill.Size = UDim2.new(0, 0, 1, 0)
			fill.Position = UDim2.fromOffset(0, 0)
			fill.Parent = track

			local knob = Instance.new("Frame")
			knob.BackgroundColor3 = Theme.Red2
			knob.BorderSizePixel = 0
			knob.Size = UDim2.fromOffset(14, 14)
			knob.Position = UDim2.new(0, -2, -2, 0)
			knob.Parent = track

			local value = initial or min
			step = step or 1

			local function setValue(v)
				v = math.clamp(v, min, max)
				-- snap
				v = math.floor((v - min) / step + 0.5) * step + min
				v = math.clamp(v, min, max)
				value = v

				local t = (value - min) / (max - min)
				fill.Size = UDim2.new(t, 0, 1, 0)
				knob.Position = UDim2.new(t, -2, -2, 0)
				valLbl.Text = tostring(value)

				if onChanged then onChanged(value) end
			end

			setValue(value)

			local function updateFromX(x)
				local absX = x - track.AbsolutePosition.X
				local t = math.clamp(absX / track.AbsoluteSize.X, 0, 1)
				local v = min + t * (max - min)
				setValue(v)
			end

			local dragging = false
			local function onPress(input)
				dragging = true
				if input.Position then
					updateFromX(input.Position.X)
				end
			end
			local function onRelease() dragging = false end

			track.InputBegan:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
					onPress(input)
				end
			end)

			track.InputEnded:Connect(function(input)
				if dragging then onRelease() end
			end)

			track.InputChanged:Connect(function(input)
				if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
					onPress(input)
				end
			end)

			container.Parent = parent
			return container
		end

		-- Build tab content frames
		local function makeTabFrame()
			local frame = Instance.new("Frame")
			frame.BackgroundTransparency = 1
			frame.BorderSizePixel = 0
			frame.Size = UDim2.new(1, 0, 1, 0)
			frame.Visible = false
			frame.Parent = scroll
			return frame
		end

		-- Create frames per tab and fill content
		for _, tab in ipairs(tabNames) do
			-- tab button
			makeTabButton(table.find(tabNames, tab) or 1, tab)

			local frame = makeTabFrame()
			tabs[tab.key] = frame

			-- layout within each tab frame
			local tabList = Instance.new("UIListLayout")
			tabList.Padding = UDim.new(0, 10)
			tabList.SortOrder = Enum.SortOrder.LayoutOrder
			tabList.Parent = frame

			local yIndex = 0
			local function addSectionTitle(text)
				local lbl = sectionLabel(text)
				lbl.Parent = frame
			end

			local function addSpacer(h)
				local sp = Instance.new("Frame")
				sp.BackgroundTransparency = 1
				sp.Size = UDim2.new(1, 0, 0, h or 8)
				sp.Parent = frame
			end

			-- FARM
			if tab.key == "FARM" then
				addSectionTitle("⛏️ FARM")

				createToggle(frame, "Auto Farm Level (⚠️ stub)", false, function(v)
					UI.toggles.FARM_Level = v
					status.Text = v and "LEVEL: ON (stub)" or "LEVEL: OFF"
				end)

				createToggle(frame, "Auto Quest (⚠️ stub)", false, function(v)
					UI.toggles.FARM_Quest = v
					status.Text = v and "QUEST: ON (stub)" or "QUEST: OFF"
				end)

				createToggle(frame, "Auto Farm NPC (⚠️ stub)", false, function(v)
					UI.toggles.FARM_NPC = v
					status.Text = v and "NPC: ON (stub)" or "NPC: OFF"
				end)

				createToggle(frame, "Auto Farm Bosses (⚠️ stub)", false, function(v)
					UI.toggles.FARM_Boss = v
					status.Text = v and "BOSS: ON (stub)" or "BOSS: OFF"
				end)

				addSpacer(2)
				local note = Instance.new("TextLabel")
				note.BackgroundTransparency = 1
				note.Size = UDim2.new(1, -16, 0, 80)
				note.TextWrapped = true
				note.Font = Enum.Font.Gotham
				note.TextSize = 12
				note.TextColor3 = Theme.Warn
				note.TextXAlignment = Enum.TextXAlignment.Left
				note.Text = "⚠️ Este hub NO implementa automatización de farmeo/quests.\nRellena los stubs con lógica permitida por tu entorno."
				note.Parent = frame

			-- ITEMS
			elseif tab.key == "ITEMS" then
				addSectionTitle("🧰 ITEMS")

				createToggle(frame, "God's Chalice Locator (detect)", false, function(v)
					UI.toggles.ITEMS_GodsChalice = v
					status.Text = v and "CHALICE: ON" or "CHALICE: OFF"
				end)

				createToggle(frame, "Fist of Darkness Locator (detect)", false, function(v)
					UI.toggles.ITEMS_FistOfDarkness = v
					status.Text = v and "FIST: ON" or "FIST: OFF"
				end)

				addSpacer(6)
				local note = Instance.new("TextLabel")
				note.BackgroundTransparency = 1
				note.Size = UDim2.new(1, -16, 0, 65)
				note.TextWrapped = true
				note.Font = Enum.Font.Gotham
				note.TextSize = 12
				note.TextColor3 = Theme.Muted
				note.TextXAlignment = Enum.TextXAlignment.Left
				note.Text = "🔎 Los detectores escanean objetos presentes en el mundo.\nSi el juego no replica el nombre/descendencia, no podrán localizarlo."
				note.Parent = frame

			-- SERVER
			elseif tab.key == "SERVER" then
				addSectionTitle("🌐 SERVER")

				createToggle(frame, "Auto Server Hop (⚠️ stub)", false, function(v)
					UI.toggles.SERVER_AutoHop = v
					status.Text = v and "HOP: ON (stub)" or "HOP: OFF"
				end)

				createToggle(frame, "Rejoin Server (⚠️ stub)", false, function(v)
					UI.toggles.SERVER_Rejoin = v
					status.Text = v and "REJOIN: ON (stub)" or "REJOIN: OFF"
				end)

				local btn = Instance.new("TextButton")
				btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
				btn.BorderSizePixel = 0
				btn.TextColor3 = Theme.Text
				btn.Font = Enum.Font.GothamBold
				btn.TextSize = 13
				btn.AutoButtonColor = true
				btn.Size = UDim2.new(1, -16, 0, 40)
				btn.Text = "Buscar Servidores (stub)"
				btn.Parent = frame

				btn.MouseButton1Click:Connect(function()
					safeCall(function()
						status.Text = "SEARCH (stub)"
						task.wait(0.3)
						status.Text = "READY"
						warn("[HUNTER HUB] Server search está en stub por limitaciones de APIs públicas.")]
					end)
				end)

			-- MISC
			elseif tab.key == "MISC" then
				addSectionTitle("⚙️ MISC")

				createToggle(frame, "Aplicar Velocidad (WalkSpeed)", false, function(v)
					UI.toggles.MISC_Speed = v
				end)

				createSlider(frame, "WalkSpeed", 8, 120, UI.sliders.Speed, 1, function(v)
					UI.sliders.Speed = v
					if UI.toggles.MISC_Speed then
						local hum = getHumanoid()
						if hum then hum.WalkSpeed = v end
					end
				end)

				createToggle(frame, "Aplicar Salto (JumpPower)", false, function(v)
					UI.toggles.MISC_Jump = v
				end)

				createSlider(frame, "JumpPower", 20, 200, UI.sliders.Jump, 1, function(v)
					UI.sliders.Jump = v
					if UI.toggles.MISC_Jump then
						local hum = getHumanoid()
						if hum then hum.JumpPower = v end
					end
				end)

				-- Teleports (conservador: intenta a partes si existen por nombre aproximado)
				local tpTitle = Instance.new("TextLabel")
				tpTitle.BackgroundTransparency = 1
				tpTitle.Size = UDim2.new(1, -16, 0, 18)
				tpTitle.Font = Enum.Font.GothamBold
				tpTitle.TextSize = 13
				tpTitle.TextColor3 = Theme.Text
				tpTitle.TextXAlignment = Enum.TextXAlignment.Left
				tpTitle.Text = "🧭 Teletransportes"
				tpTitle.Parent = frame

				local function addTPButton(text, predicate)
					local b = Instance.new("TextButton")
					b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
					b.BorderSizePixel = 0
					b.TextColor3 = Theme.Text
					b.Font = Enum.Font.GothamBold
					b.TextSize = 13
					b.AutoButtonColor = true
					b.Size = UDim2.new(1, -16, 0, 40)
					b.Text = text
					b.Parent = frame

					b.MouseButton1Click:Connect(function()
						safeCall(function()
							local hrp = getHRP()
							if not hrp then return end

							-- Scan workspace for targets (best effort).
							local targetPart = nil
							for _, inst in ipairs(workspace:GetDescendants()) do
								if inst:IsA("BasePart") then
									if predicate(inst) then
										targetPart = inst
										break
									end
								end
							end

							if targetPart then
								hrp.CFrame = targetPart.CFrame + Vector3.new(0, 3, 0)
								status.Text = "TP OK"
								task.wait(0.6)
								status.Text = "READY"
							else
								status.Text = "TP NOT FOUND"
								task.wait(0.8)
								status.Text = "READY"
							end
						end)
					end)
				end

				addTPButton("TP: Island Center (heuristic)", function(part)
					-- heuristic: look for parts named "Spawn" / "SpawnLocation" / "Center" etc.
					local n = (part.Name or ""):lower()
					return n:find("spawn") or n:find("center") or n:find("centerpoint")
				end)

				addTPButton("TP: Nearest NPC (if any)", function(part)
					-- heuristic: NPC models often have "Humanoid" in descendants;
					-- but we only get parts here. We'll look for common NPC root names.
					local n = (part.Name or ""):lower()
					return n == "humanoidrootpart" or n:find("npc") or n:find("boss")
				end)

				-- Character info
				local info = Instance.new("TextLabel")
				info.BackgroundColor3 = Color3.fromRGB(14, 14, 14)
				info.BorderSizePixel = 0
				info.Size = UDim2.new(1, -16, 0, 78)
				info.TextColor3 = Theme.Muted
				info.Font = Enum.Font.Gotham
				info.TextSize = 12
				info.TextWrapped = true
				info.TextXAlignment = Enum.TextXAlignment.Left
				info.Text = "👤 Info: Esperando personaje..."
				info.Parent = frame

				-- Update loop for info and toggles
				local function updateInfo()
					local hum = getHumanoid()
					local hrp = getHRP()
					local lvl = "?"
					-- Without game-specific APIs, we can only show what exists.
					local name = LocalPlayer and LocalPlayer.Name or "LocalPlayer"

					info.Text = ("👤 Player: %s\n🧠 Level: %s\n📍 Pos: %s"):format(
						name,
						lvl,
						hrp and tostring(hrp.Position) or "N/A"
					)
				end

				-- Expose update function for outside loop
				UI._updateInfo = updateInfo
			end
		end

		-- Default tab
		setActiveTab("FARM")
		return screenGui, root, scroll
	end)

	if not ok then
		warn("[HUNTER HUB] UI create failed: " .. tostring(err))
	end
end

-----------------------------
-- Logic Modules (safe / non-automation)
-----------------------------
local Modules = {}

-- ITEMS locator module (observable scan)
Modules.ItemsLocator = {
	running = false,
	queue = {},
	lastNotify = {},
}

local function notify(text, color)
	-- Minimal notification via ScreenGui: reuse simple print fallback
	print("[HUNTER HUB] " .. text)
end

local function findObjectByNameSubstring(substr)
	substr = (substr or ""):lower()
	if substr == "" then return nil end

	for _, inst in ipairs(workspace:GetDescendants()) do
		-- If the item is a Tool/Model/Part with name includes substring
		local name = (inst.Name or ""):lower()
		if name:find(substr) then
			-- Prefer BasePart to teleport/marker, but return instance anyway.
			return inst
		end
	end
	return nil
end

function Modules.ItemsLocator:start()
	if self.running then return end
	self.running = true

	task.spawn(function()
		while UI.enabled and self.running do
			safeCall(function()
				-- GOD'S CHALICE
				if UI.toggles.ITEMS_GodsChalice then
					local obj = findObjectByNameSubstring("god") or findObjectByNameSubstring("chalice")
					if obj then
						-- Basic cooldown to avoid spam
						local key = "GodsChalice"
						if (self.lastNotify[key] or 0) + 8 < os.clock() then
							self.lastNotify[key] = os.clock()
							notify("✅ God's Chalice detectado: " .. obj:GetFullName(), Theme.Good)
						end
					end
				end

				-- FIST OF DARKNESS
				if UI.toggles.ITEMS_FistOfDarkness then
					local obj = findObjectByNameSubstring("fist") or findObjectByNameSubstring("darkness")
					if obj then
						local key = "FistOfDarkness"
						if (self.lastNotify[key] or 0) + 8 < os.clock() then
							self.lastNotify[key] = os.clock()
							notify("✅ Fist of Darkness detectado: " .. obj:GetFullName(), Theme.Good)
						end
					end
				end
			end)

			task.wait(2.5)
		end
	end)
end

function Modules.ItemsLocator:stop()
	self.running = false
end

-- MISC module for speed/jump
Modules.Misc = {
	running = false
}

function Modules.Misc:start()
	if self.running then return end
	self.running = true
	task.spawn(function()
		while UI.enabled and self.running do
			safeCall(function()
				local hum = getHumanoid()
				if hum then
					if UI.toggles.MISC_Speed then
						hum.WalkSpeed = UI.sliders.Speed
					end
					if UI.toggles.MISC_Jump then
						-- JumpPower exists; if using Humanoid properties differ, pcall
						pcall(function()
							hum.JumpPower = UI.sliders.Jump
						end)
					end
				end

				if UI._updateInfo then
					UI._updateInfo()
				end
			end)
			task.wait(1)
		end
	end)
end

function Modules.Misc:stop()
	self.running = false
end

-----------------------------
-- Loader example-friendly toggle
-----------------------------
local function init()
	createUI()

	-- Start safe modules
	Modules.ItemsLocator:start()
	Modules.Misc:start()

	-- Listen character respawns to keep speed/jump
	local Player = Players.LocalPlayer
	Player.CharacterAdded:Connect(function()
		task.wait(0.4)
		safeCall(function()
			local hum = getHumanoid()
			if hum then
				if UI.toggles.MISC_Speed then hum.WalkSpeed = UI.sliders.Speed end
				if UI.toggles.MISC_Jump then
					pcall(function() hum.JumpPower = UI.sliders.Jump end)
				end
			end
		end)
	end)
end

-- Run init safely
safeCall(init)

-- Return table for potential external usage (optional)
return {
	name = HUB_NAME,
	version = "1.0.0",
	modules = Modules,
}
