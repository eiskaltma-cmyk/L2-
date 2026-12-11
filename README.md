--========================================================
-- KAMUI (DIMENSION + GHOST + PLAYER SEARCH) & AMATERASU
-- Place as a LocalScript inside StarterPlayerScripts
--========================================================

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local Debris = game:GetService("Debris")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")
local Mouse = Player:GetMouse()

--========================================================
-- SETTINGS
--========================================================

local DARK_BG = Color3.fromRGB(16, 4, 4)
local KAMUI_RED = Color3.fromRGB(190, 20, 20)
local DIMENSION_BLACK = Color3.fromRGB(8, 0, 0)
local FLAME_BLACK = Color3.fromRGB(10, 8, 12)
local FLAME_EMBER = Color3.fromRGB(140, 15, 25)

local DIMENSION_POSITION = Vector3.new(0, 10000, 0)
local KAMUI_COOLDOWN = 1.5
local AMATERASU_COOLDOWN = 2.0

local FLAME_DURATION = 6.0
local BURN_TICK_INTERVAL = 0.5
local BURN_DAMAGE_PER_TICK = 8
local BURN_RADIUS = 8

-- Animations & Sounds
local KAMUI_ANIM_ID = "32729592"
local TELEPORT_EMOTE_ID = "133631846764964"
local TELEPORT_CHARGE_SOUND_ID = 5066021887
local FLASH_IMAGE_ID = "135542686675252"
local FLASH_SOUND_ID = "132492029022208"
local FLAME_TEXTURE = "rbxassetid://242563111"

-- Ghost Settings
local GHOST_MOVE_STEP = 2.5
local GHOST_DROP_OFFSET = Vector3.new(0, 35, 0)

--========================================================
-- STATE
--========================================================

local lastKamuiUse = 0
local lastAmaterasuUse = 0

local inKamui = false
local isWarping = false
local isCastingAmaterasu = false

-- Ghost State
local isGhost = false
local ghostAnchor = nil
local ghostCamPart = nil
local ghostConn = nil

local returnPosition
local dimensionFolder
local activeFlamesFolder
local originalLighting
local savedTransparencies = {}
local targetGui

local Character
local Humanoid
local Root

--========================================================
-- CHARACTER SETUP
--========================================================

local function getCharacter()
	Character = Player.Character or Player.CharacterAdded:Wait()
	Humanoid = Character:WaitForChild("Humanoid")
	Root = Character:WaitForChild("HumanoidRootPart")
end

getCharacter()

--========================================================
-- SHARED HELPERS
--========================================================

local function create(class, props, parent)
	local obj = Instance.new(class)
	for prop, value in pairs(props) do
		obj[prop] = value
	end
	obj.Parent = parent
	return obj
end

local function isReady(lastUse, cooldown)
	local now = os.clock()
	if now - lastUse < cooldown then
		return false, lastUse
	end
	return true, now
end

local function isNpcModel(model)
	if not model or not model:IsA("Model") then return false end
	if model == Character then return false end
	local hum = model:FindFirstChildOfClass("Humanoid")
	if not hum then return false end
	if Players:GetPlayerFromCharacter(model) then
		return false
	end
	return true
end

local function playAnimation(animId, startTime, speed, looped)
	if not Humanoid then return nil end

	local animator = Humanoid:FindFirstChildOfClass("Animator")
	if not animator then
		animator = Instance.new("Animator")
		animator.Parent = Humanoid
	end

	local animation = Instance.new("Animation")
	animation.AnimationId = "rbxassetid://" .. tostring(animId)

	local ok, track = pcall(function()
		return animator:LoadAnimation(animation)
	end)

	if ok and track then
		pcall(function()
			track.Looped = looped or false
			track:Play()
			if startTime then track.TimePosition = startTime end
			if speed then track:AdjustSpeed(speed) end
		end)
		return track
	end

	return nil
end

local function playSound(soundId, parent, volume, looped)
	if not parent then return nil end

	local sound = Instance.new("Sound")
	sound.SoundId = "rbxassetid://" .. tostring(soundId)
	sound.Volume = volume or 1
	sound.Looped = looped or false
	sound.Parent = parent

	pcall(function()
		sound:Play()
	end)

	if not looped then
		Debris:AddItem(sound, 10)
	end

	return sound
end

local function hideCharacter()
	if not Character then return end
	savedTransparencies = {}

	for _, desc in ipairs(Character:GetDescendants()) do
		if desc:IsA("BasePart") and desc ~= Root then
			savedTransparencies[desc] = desc.Transparency
			desc.Transparency = 1
		elseif desc:IsA("Decal") then
			savedTransparencies[desc] = desc.Transparency
			desc.Transparency = 1
		end
	end
end

local function showCharacter()
	for obj, oldTransparency in pairs(savedTransparencies) do
		if obj and obj.Parent then
			obj.Transparency = oldTransparency
		end
	end
	table.clear(savedTransparencies)
end

local function screenFlash(imageId, soundId, tintColor, imageColor)
	local flashGui = Instance.new("ScreenGui")
	flashGui.Name = "UchihaEffectGui"
	flashGui.IgnoreGuiInset = true
	flashGui.ResetOnSpawn = false
	flashGui.DisplayOrder = 150
	flashGui.Parent = PlayerGui

	local image = create("ImageLabel", {
		Size = UDim2.fromOffset(700, 700),
		Position = UDim2.fromScale(0.5, 0.5),
		AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundTransparency = 1,
		Image = "rbxassetid://" .. tostring(imageId),
		ImageColor3 = imageColor or Color3.new(1, 1, 1),
		ImageTransparency = 0,
		ZIndex = 1
	}, flashGui)

	local flash = create("Frame", {
		Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = tintColor or Color3.new(0, 0, 0),
		BackgroundTransparency = 0.4,
		BorderSizePixel = 0,
		ZIndex = 2
	}, flashGui)

	if soundId then
		playSound(soundId, flashGui, 1)
	end

	TweenService:Create(image, TweenInfo.new(0.8), { ImageTransparency = 1 }):Play()
	TweenService:Create(flash, TweenInfo.new(0.8), { BackgroundTransparency = 1 }):Play()

	Debris:AddItem(flashGui, 1.2)
end

local function warpEffect(callback)
	local blur = Instance.new("BlurEffect")
	blur.Size = 0
	blur.Parent = Lighting

	local first = TweenService:Create(blur, TweenInfo.new(0.1), { Size = 24 })
	first:Play()
	first.Completed:Wait()

	if callback then
		callback()
	end

	local second = TweenService:Create(blur, TweenInfo.new(0.1), { Size = 0 })
	second:Play()
	second.Completed:Wait()

	blur:Destroy()
end

--========================================================
-- KAMUI GHOST MODE (ANCHORED PHASING)
--========================================================

local function stopGhost(warpToCam)
	if not isGhost and not ghostConn and not ghostAnchor and not ghostCamPart then
		return
	end

	isGhost = false

	if ghostConn then
		ghostConn:Disconnect()
		ghostConn = nil
	end

	local cam = Workspace.CurrentCamera
	if warpToCam and ghostCamPart and Root then
		Root.CFrame = CFrame.new(ghostCamPart.Position)
	end

	if ghostCamPart then
		ghostCamPart:Destroy()
		ghostCamPart = nil
	end

	if ghostAnchor then
		ghostAnchor:Destroy()
		ghostAnchor = nil
	end

	if cam and Humanoid then
		cam.CameraSubject = Humanoid
	end
end

local function startGhost()
	if isGhost or not Character or not Root or not Humanoid then return end

	local cam = Workspace.CurrentCamera
	if not cam then return end

	isGhost = true

	ghostCamPart = create("Part", {
		Name = "KamuiGhostCamPart",
		Size = Vector3.new(1, 1, 1),
		Position = Root.Position + Vector3.new(0, 2, 0),
		Anchored = true,
		Transparency = 1,
		CanCollide = false
	}, Workspace)

	ghostAnchor = create("Part", {
		Name = "KamuiGhostAnchor",
		Size = Vector3.new(15, 1, 15),
		Position = Root.Position - GHOST_DROP_OFFSET,
		Anchored = true,
		Color = KAMUI_RED,
		Material = Enum.Material.Neon,
		CanCollide = true
	}, Workspace)

	Root.CFrame = ghostAnchor.CFrame + Vector3.new(0, 3, 0)
	cam.CameraSubject = ghostCamPart

	ghostConn = RunService.Heartbeat:Connect(function()
		if not isGhost or not Root or not Humanoid or not ghostAnchor or not ghostCamPart then
			return
		end

		Root.CFrame = ghostAnchor.CFrame + Vector3.new(0, 3, 0)
		Root.AssemblyLinearVelocity = Vector3.zero

		local moveDir = Humanoid.MoveDirection
		if moveDir.Magnitude > 0 then
			local camCF = cam.CFrame
			local look = camCF.LookVector
			local right = camCF.RightVector
			local walkDir = Vector3.new(moveDir.X, 0, moveDir.Z)
			local localMove = camCF:VectorToObjectSpace(walkDir)
			local flyVec = (look * -localMove.Z) + (right * localMove.X)

			if flyVec.Magnitude > 0 then
				ghostCamPart.CFrame = ghostCamPart.CFrame + (flyVec.Unit * GHOST_MOVE_STEP)
			end
		end
	end)
end

local function toggleGhost()
	if isGhost then
		stopGhost(true)
	else
		startGhost()
	end
end

--========================================================
-- KAMUI DIMENSION & LIGHTING
--========================================================

local function createDimension()
	if dimensionFolder then return end

	dimensionFolder = Instance.new("Folder")
	dimensionFolder.Name = "KamuiDimension"
	dimensionFolder.Parent = Workspace

	local area = 300
	local height = 150

	local function makePart(size, position, color)
		return create("Part", {
			Size = size,
			Position = position,
			Anchored = true,
			CanCollide = true,
			Material = Enum.Material.SmoothPlastic,
			Color = color or DIMENSION_BLACK
		}, dimensionFolder)
	end

	makePart(Vector3.new(area, 1, area), DIMENSION_POSITION, DIMENSION_BLACK)
	makePart(Vector3.new(area, 1, area), DIMENSION_POSITION + Vector3.new(0, height, 0), DIMENSION_BLACK)

	local walls = {
		{ Vector3.new(area, height, 1), Vector3.new(0, height / 2, area / 2) },
		{ Vector3.new(area, height, 1), Vector3.new(0, height / 2, -area / 2) },
		{ Vector3.new(1, height, area), Vector3.new(area / 2, height / 2, 0) },
		{ Vector3.new(1, height, area), Vector3.new(-area / 2, height / 2, 0) }
	}

	for _, wall in ipairs(walls) do
		makePart(wall[1], DIMENSION_POSITION + wall[2])
	end

	local seed = 12345
	local function random(minimum, maximum)
		seed = (seed * 9301 + 49297) % 233280
		return minimum + (seed / 233280) * (maximum - minimum)
	end

	for _ = 1, 40 do
		local x = random(-120, 120)
		local z = random(-120, 120)
		local sx = random(10, 20)
		local sy = random(18, 30)
		local sz = random(10, 20)

		local block = makePart(
			Vector3.new(sx, sy, sz),
			DIMENSION_POSITION + Vector3.new(x, sy / 2, z),
			Color3.new(1, 1, 1)
		)

		local light = Instance.new("PointLight")
		light.Brightness = 2
		light.Range = 18
		light.Parent = block
	end
end

createDimension()

local function setKamuiLighting(enabled)
	if enabled then
		if originalLighting then return end
		originalLighting = {
			Ambient = Lighting.Ambient,
			OutdoorAmbient = Lighting.OutdoorAmbient,
			FogColor = Lighting.FogColor,
			FogStart = Lighting.FogStart,
			FogEnd = Lighting.FogEnd
		}

		Lighting.Ambient = Color3.new(0, 0, 0)
		Lighting.OutdoorAmbient = Color3.new(0, 0, 0)
		Lighting.FogColor = Color3.new(0, 0, 0)
		Lighting.FogStart = 20
		Lighting.FogEnd = 180
	elseif originalLighting then
		for prop, value in pairs(originalLighting) do
			Lighting[prop] = value
		end
		originalLighting = nil
	end
end

--========================================================
-- KAMUI TELEPORT LOGIC & INTERFACE
--========================================================

local function closeTargetGui()
	if targetGui then
		targetGui:Destroy()
		targetGui = nil
	end
end

local function returnFromKamui()
	if isWarping or not Root or not Humanoid then return end
	local ok, newTime = isReady(lastKamuiUse, KAMUI_COOLDOWN)
	if not ok then return end
	lastKamuiUse = newTime

	isWarping = true
	closeTargetGui()
	stopGhost(false)
	playAnimation(KAMUI_ANIM_ID)

	warpEffect(function()
		setKamuiLighting(false)
		showCharacter()
		if returnPosition and Root then
			Root.CFrame = returnPosition
		end
		inKamui = false
		screenFlash(FLASH_IMAGE_ID, FLASH_SOUND_ID)
	end)

	isWarping = false
end

local function kamuiWarpTo(mode, targetPlayer)
	if isWarping or not Root or not Humanoid then return end
	local ok, newTime = isReady(lastKamuiUse, KAMUI_COOLDOWN)
	if not ok then return end
	lastKamuiUse = newTime

	isWarping = true
	closeTargetGui()
	stopGhost(false)

	if not inKamui then
		returnPosition = Root.CFrame
	end

	local emoteTrack = playAnimation(TELEPORT_EMOTE_ID) or playAnimation(KAMUI_ANIM_ID)
	playSound(TELEPORT_CHARGE_SOUND_ID, Root, 0.8)

	task.wait(0.25)

	warpEffect(function()
		setKamuiLighting(true)
		hideCharacter()
		if Root then
			Root.CFrame = CFrame.new(DIMENSION_POSITION + Vector3.new(0, 5, 0))
		end
		screenFlash(FLASH_IMAGE_ID, FLASH_SOUND_ID)
	end)

	if mode == "Dimension" then
		showCharacter()
		inKamui = true
	elseif mode == "Player" then
		task.wait(0.45)

		local targetChar = targetPlayer and targetPlayer.Character
		local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")

		warpEffect(function()
			setKamuiLighting(false)
			if Root then
				if targetRoot then
					Root.CFrame = targetRoot.CFrame * CFrame.new(0, 0, -5)
				elseif returnPosition then
					Root.CFrame = returnPosition
				end
			end
			showCharacter()
			inKamui = false
			screenFlash(FLASH_IMAGE_ID, FLASH_SOUND_ID)
		end)
	end

	if emoteTrack then
		pcall(function()
			emoteTrack:Stop(0.1)
		end)
	end

	isWarping = false
end

local function openKamuiMenu()
	if isWarping then return end

	if targetGui then
		closeTargetGui()
		return
	end

	targetGui = create("ScreenGui", {
		Name = "KamuiTargetGui",
		ResetOnSpawn = false,
		DisplayOrder = 200
	}, PlayerGui)

	local panel = create("Frame", {
		Size = UDim2.fromOffset(256, 384),
		Position = UDim2.new(0.5, -128, 0.5, -192),
		BackgroundColor3 = DARK_BG,
		BorderSizePixel = 0
	}, targetGui)
	Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 12)
	create("UIStroke", { Color = KAMUI_RED, Thickness = 2 }, panel)

	create("TextLabel", {
		Size = UDim2.new(1, -20, 0, 32),
		Position = UDim2.fromOffset(10, 8),
		BackgroundTransparency = 1,
		Text = "KAMUI WARP",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 15
	}, panel)

	-- 1. Kamui Dimension Button (Enter or Leave)
	local dimBtn = create("TextButton", {
		Size = UDim2.new(1, -20, 0, 34),
		Position = UDim2.fromOffset(10, 44),
		BackgroundColor3 = Color3.fromRGB(120, 10, 10),
		Text = inKamui and "Leave Kamui Dimension" or "Kamui Dimension",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 13
	}, panel)
	Instance.new("UICorner", dimBtn).CornerRadius = UDim.new(0, 8)
	dimBtn.Activated:Connect(function()
		if inKamui then
			returnFromKamui()
		else
			kamuiWarpTo("Dimension")
		end
	end)

	-- 2. Ghost Button directly under Kamui Dimension
	local ghostBtn = create("TextButton", {
		Name = "GhostButton",
		Size = UDim2.new(1, -20, 0, 34),
		Position = UDim2.fromOffset(10, 84),
		BackgroundColor3 = isGhost and Color3.fromRGB(160, 25, 25) or Color3.fromRGB(55, 16, 16),
		Text = isGhost and "Ghost: ON" or "Ghost",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 13
	}, panel)
	Instance.new("UICorner", ghostBtn).CornerRadius = UDim.new(0, 8)
	ghostBtn.Activated:Connect(function()
		toggleGhost()
		ghostBtn.Text = isGhost and "Ghost: ON" or "Ghost"
		ghostBtn.BackgroundColor3 = isGhost and Color3.fromRGB(160, 25, 25) or Color3.fromRGB(55, 16, 16)
	end)

	-- 3. Search Bar for Players
	local searchBox = create("TextBox", {
		Name = "PlayerSearchBox",
		Size = UDim2.new(1, -66, 0, 32),
		Position = UDim2.fromOffset(10, 124),
		BackgroundColor3 = Color3.fromRGB(28, 10, 10),
		Text = "",
		PlaceholderText = "Search player...",
		PlaceholderColor3 = Color3.fromRGB(170, 140, 140),
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.Gotham,
		TextSize = 12,
		ClearTextOnFocus = false
	}, panel)
	Instance.new("UICorner", searchBox).CornerRadius = UDim.new(0, 7)

	local searchBtn = create("TextButton", {
		Name = "SearchButton",
		Size = UDim2.fromOffset(48, 32),
		Position = UDim2.new(1, -58, 0, 124),
		BackgroundColor3 = KAMUI_RED,
		Text = "Search",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 11
	}, panel)
	Instance.new("UICorner", searchBtn).CornerRadius = UDim.new(0, 7)

	local scroll = create("ScrollingFrame", {
		Size = UDim2.new(1, -20, 1, -206),
		Position = UDim2.fromOffset(10, 162),
		BackgroundTransparency = 1,
		ScrollBarThickness = 5
	}, panel)

	local layout = create("UIListLayout", {
		Padding = UDim.new(0, 6)
	}, scroll)

	local playerButtons = {}

	local function refreshPlayerList(queryText)
		local query = string.lower((queryText or ""):match("^%s*(.-)%s*$") or "")
		for _, entry in ipairs(playerButtons) do
			local matches = (query == "") or string.find(string.lower(entry.player.Name), query, 1, true) ~= nil
			entry.button.Visible = matches
		end
	end

	for _, other in ipairs(Players:GetPlayers()) do
		if other ~= Player then
			local btn = create("TextButton", {
				Size = UDim2.new(1, 0, 0, 34),
				BackgroundColor3 = Color3.fromRGB(35, 12, 12),
				Text = other.Name,
				TextColor3 = Color3.new(1, 1, 1),
				Font = Enum.Font.GothamBold,
				TextSize = 12
			}, scroll)
			Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 7)

			btn.Activated:Connect(function()
				kamuiWarpTo("Player", other)
			end)

			table.insert(playerButtons, {
				player = other,
				button = btn
			})
		end
	end

	searchBox:GetPropertyChangedSignal("Text"):Connect(function()
		refreshPlayerList(searchBox.Text)
	end)

	searchBtn.Activated:Connect(function()
		refreshPlayerList(searchBox.Text)
		for _, entry in ipairs(playerButtons) do
			if entry.button.Visible then
				kamuiWarpTo("Player", entry.player)
				break
			end
		end
	end)

	layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		scroll.CanvasSize = UDim2.fromOffset(0, layout.AbsoluteContentSize.Y + 6)
	end)

	local closeBtn = create("TextButton", {
		Size = UDim2.new(1, -20, 0, 30),
		Position = UDim2.new(0, 10, 1, -38),
		BackgroundColor3 = Color3.fromRGB(50, 50, 50),
		Text = "Close",
		TextColor3 = Color3.new(1, 1, 1),
		Font = Enum.Font.GothamBold,
		TextSize = 12
	}, panel)
	Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 7)
	closeBtn.Activated:Connect(closeTargetGui)
end

--========================================================
-- AMATERASU BLACK FLAMES LOGIC (NPC-ONLY)
--========================================================

local function getFlameFolder()
	if activeFlamesFolder and activeFlamesFolder.Parent then
		return activeFlamesFolder
	end

	activeFlamesFolder = Instance.new("Folder")
	activeFlamesFolder.Name = "AmaterasuFlames"
	activeFlamesFolder.Parent = Workspace
	return activeFlamesFolder
end

local function attachBlackFlameParticles(parent)
	local emitter = create("ParticleEmitter", {
		Name = "AmaterasuParticles",
		Texture = FLAME_TEXTURE,
		Rate = 75,
		Lifetime = NumberRange.new(0.35, 0.85),
		Speed = NumberRange.new(3, 10),
		SpreadAngle = Vector2.new(35, 35),
		Size = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 1.4),
			NumberSequenceKeypoint.new(0.5, 2.6),
			NumberSequenceKeypoint.new(1, 0)
		}),
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0.1),
			NumberSequenceKeypoint.new(0.7, 0.35),
			NumberSequenceKeypoint.new(1, 1)
		}),
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, FLAME_BLACK),
			ColorSequenceKeypoint.new(0.65, FLAME_BLACK),
			ColorSequenceKeypoint.new(1, FLAME_EMBER)
		}),
		LightEmission = 0.15,
		RotSpeed = NumberRange.new(-120, 120),
		Parent = parent
	})

	create("PointLight", {
		Name = "AmaterasuLight",
		Color = FLAME_EMBER,
		Brightness = 2.5,
		Range = 12
	}, parent)

	return emitter
end

local function applyNpcBurnEffect(npcModel)
	if not isNpcModel(npcModel) then return end

	local hum = npcModel:FindFirstChildOfClass("Humanoid")
	local npcRoot = npcModel:FindFirstChild("HumanoidRootPart") or npcModel.PrimaryPart
	if not hum or not npcRoot or hum.Health <= 0 then return end
	if npcRoot:FindFirstChild("AmaterasuBurnMarker") then return end

	local marker = Instance.new("BoolValue")
	marker.Name = "AmaterasuBurnMarker"
	marker.Parent = npcRoot

	local hl = create("Highlight", {
		Name = "AmaterasuHighlight",
		Adornee = npcModel,
		FillColor = FLAME_BLACK,
		OutlineColor = FLAME_EMBER,
		FillTransparency = 0.25,
		OutlineTransparency = 0.1
	}, npcModel)

	attachBlackFlameParticles(npcRoot)

	task.spawn(function()
		local elapsed = 0
		while elapsed < FLAME_DURATION and hum.Health > 0 and npcRoot.Parent do
			task.wait(BURN_TICK_INTERVAL)
			elapsed += BURN_TICK_INTERVAL

			if hum.Health > 0 and isNpcModel(npcModel) then
				hum.Health = math.max(0, hum.Health - BURN_DAMAGE_PER_TICK)
			end
		end

		if hl and hl.Parent then hl:Destroy() end
		if marker and marker.Parent then marker:Destroy() end
		for _, child in ipairs(npcRoot:GetChildren()) do
			if child.Name == "AmaterasuParticles" or child.Name == "AmaterasuLight" then
				child:Destroy()
			end
		end
	end)
end

local function spawnAmaterasuAt(hitPosition, hitPart)
	if isCastingAmaterasu or not Root or not Humanoid then return end
	local ok, newTime = isReady(lastAmaterasuUse, AMATERASU_COOLDOWN)
	if not ok then return end
	lastAmaterasuUse = newTime

	isCastingAmaterasu = true
	playAnimation(KAMUI_ANIM_ID)
	screenFlash(FLASH_IMAGE_ID, FLASH_SOUND_ID, FLAME_BLACK, FLAME_EMBER)

	local anchor = create("Part", {
		Name = "AmaterasuAnchor",
		Size = Vector3.new(2, 2, 2),
		Position = hitPosition + Vector3.new(0, 1, 0),
		Anchored = true,
		CanCollide = false,
		Transparency = 1
	}, getFlameFolder())

	attachBlackFlameParticles(anchor)

	local hitModel = hitPart and hitPart:FindFirstAncestorOfClass("Model")
	if isNpcModel(hitModel) then
		applyNpcBurnEffect(hitModel)
	end

	for _, desc in ipairs(Workspace:GetDescendants()) do
		if desc:IsA("Model") and isNpcModel(desc) then
			local npcRoot = desc:FindFirstChild("HumanoidRootPart") or desc.PrimaryPart
			if npcRoot and (npcRoot.Position - hitPosition).Magnitude <= BURN_RADIUS then
				applyNpcBurnEffect(desc)
			end
		end
	end

	task.delay(FLAME_DURATION, function()
		if anchor and anchor.Parent then
			anchor:Destroy()
		end
	end)

	task.wait(0.25)
	isCastingAmaterasu = false
end

--========================================================
-- CREATE TOOLS
--========================================================

local function createTools()
	local backpack = Player:WaitForChild("Backpack")

	if not backpack:FindFirstChild("Kamui") then
		local kamuiTool = Instance.new("Tool")
		kamuiTool.Name = "Kamui"
		kamuiTool.ToolTip = "Kamui Dimension, Ghost & Player Warp"
		kamuiTool.RequiresHandle = false
		kamuiTool.CanBeDropped = false
		kamuiTool.Activated:Connect(openKamuiMenu)
		kamuiTool.Unequipped:Connect(closeTargetGui)
		kamuiTool.Parent = backpack
	end

	if not backpack:FindFirstChild("Amaterasu") then
		local amaterasuTool = Instance.new("Tool")
		amaterasuTool.Name = "Amaterasu"
		amaterasuTool.ToolTip = "Black Flames of Amaterasu (NPCs Only)"
		amaterasuTool.RequiresHandle = false
		amaterasuTool.CanBeDropped = false
		amaterasuTool.Activated:Connect(function()
			if not Mouse then return end
			local targetPos = Mouse.Hit and Mouse.Hit.Position
			if targetPos then
				spawnAmaterasuAt(targetPos, Mouse.Target)
			end
		end)
		amaterasuTool.Parent = backpack
	end
end

--========================================================
-- RESPAWN & INIT
--========================================================

Player.CharacterAdded:Connect(function()
	stopGhost(false)
	inKamui = false
	isWarping = false
	isCastingAmaterasu = false
	closeTargetGui()
	setKamuiLighting(false)
	showCharacter()
	task.wait(0.5)
	getCharacter()
	createTools()
end)

createTools()
