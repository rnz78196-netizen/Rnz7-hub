local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- GUI principal
local ScreenGui = Instance.new("ScreenGui", PlayerGui)
ScreenGui.Name = "RNZ7_HUB"
ScreenGui.ResetOnSpawn = false

-- Criador de botões
local function CreateButton(text, yIndex)
	local btn = Instance.new("TextButton", ScreenGui)
	btn.Size = UDim2.new(0, 120, 0, 40)
	btn.Position = UDim2.new(1, -130, 0, 10 + ((yIndex - 1) * 50))
	btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.TextScaled = true
	btn.Text = text
	btn.Font = Enum.Font.GothamBold
	return btn
end

-- TP para frente (70 studs)
local tpFrontBtn = CreateButton("➡️ TP Frente", 1)
tpFrontBtn.MouseButton1Click:Connect(function()
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if root then
		root.CFrame = root.CFrame + root.CFrame.LookVector * 70
	end
end)

-- TP para cima (200 studs)
local tpUpBtn = CreateButton("⬆️ TP Cima (2x clique)", 2)
tpUpBtn.MouseButton1Click:Connect(function()
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if root then
		root.CFrame = root.CFrame + Vector3.new(0, 200, 0)
	end
end)

-- ESP
local espOn = false
local espData = {}

local function CreateESP(player)
	if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
	local root = player.Character.HumanoidRootPart

	local box = Instance.new("BoxHandleAdornment")
	box.Adornee = root
	box.Size = Vector3.new(4, 6, 1)
	box.Color3 = Color3.new(1, 1, 0)
	box.AlwaysOnTop = true
	box.ZIndex = 10
	box.Transparency = 0.3
	box.Parent = root

	local billboard = Instance.new("BillboardGui", root)
	billboard.Adornee = root
	billboard.Size = UDim2.new(0, 100, 0, 30)
	billboard.StudsOffset = Vector3.new(0, 3, 0)
	billboard.AlwaysOnTop = true

	local nameLabel = Instance.new("TextLabel", billboard)
	nameLabel.Size = UDim2.new(1, 0, 1, 0)
	nameLabel.BackgroundTransparency = 1
	nameLabel.Text = player.Name
	nameLabel.TextColor3 = Color3.new(1, 1, 0)
	nameLabel.TextStrokeColor3 = Color3.new(1, 1, 1)
	nameLabel.TextStrokeTransparency = 0
	nameLabel.TextScaled = true
	nameLabel.Font = Enum.Font.GothamBold

	espData[player] = {box = box, tag = billboard}
end

local function RemoveESP(player)
	if espData[player] then
		if espData[player].box then espData[player].box:Destroy() end
		if espData[player].tag then espData[player].tag:Destroy() end
		espData[player] = nil
	end
end

local espBtn = CreateButton("ESP OFF", 3)
espBtn.MouseButton1Click:Connect(function()
	espOn = not espOn
	if espOn then
		espBtn.Text = "ESP ON"
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer then
				CreateESP(p)
			end
		end
	else
		espBtn.Text = "ESP OFF"
		for _, p in pairs(espData) do
			if p.box then p.box:Destroy() end
			if p.tag then p.tag:Destroy() end
		end
		espData = {}
	end
end)

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function()
		wait(1)
		if espOn then CreateESP(player) end
	end)
end)

Players.PlayerRemoving:Connect(function(player)
	RemoveESP(player)
end)
