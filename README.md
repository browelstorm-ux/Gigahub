-- Delta Optimized GUI
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local RunService = game:GetService("RunService")

-- Criar ScreenGui
local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
gui.Name = "DeltaExecutorUI"
gui.ResetOnSpawn = false

-- Função Auxiliar para Arredondar
local function round(parent)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = ToolNumber or UDim.new(0, 8)
	corner.Parent = parent
end

-- Botão Principal Flutuante
local toggleButton = Instance.new("TextButton", gui)
toggleButton.Size = UDim2.new(0, 60, 0, 60)
toggleButton.Position = UDim2.new(0, 10, 0.5, -30)
toggleButton.Text = "D"
toggleButton.BackgroundColor3 = Color3.fromRGB(0, 255, 150)
toggleButton.TextColor3 = Color3.fromRGB(0,0,0)
toggleButton.Font = Enum.Font.Offset
toggleButton.TextSize = 30
round(toggleButton)

-- Frame Principal
local mainFrame = Instance.new("Frame", gui)
mainFrame.Size = UDim2.new(0, 550, 0, 350)
mainFrame.Position = UDim2.new(0.5, -275, 0.5, -175)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
mainFrame.Visible = false
mainFrame.BorderSizePixel = 0
round(mainFrame)

-- Botão Minimizar
local closeBtn = Instance.new("TextButton", mainFrame)
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -35, 0, 5)
closeBtn.Text = "X"
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
closeBtn.TextColor3 = Color3.fromRGB(255,255,255)
round(closeBtn)

-- Lado Direito (Menu de Abas)
local menuFrame = Instance.new("ScrollingFrame", mainFrame)
menuFrame.Size = UDim2.new(0, 140, 1, -20)
menuFrame.Position = UDim2.new(1, -150, 0, 10)
menuFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
menuFrame.BorderSizePixel = 0
menuFrame.CanvasSize = UDim2.new(0,0,2,0)
round(menuFrame)

-- Lado Esquerdo (Conteúdo)
local contentFrame = Instance.new("ScrollingFrame", mainFrame)
contentFrame.Size = UDim2.new(0, 380, 1, -20)
contentFrame.Position = UDim2.new(0, 10, 0, 10)
contentFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
contentFrame.BorderSizePixel = 0
round(contentFrame)

-----------------------------------------------------------
-- SISTEMA DE FUNÇÕES
-----------------------------------------------------------

local function createToggle(name, parent, callback)
	local container = Instance.new("Frame", parent)
	container.Size = UDim2.new(1, -20, 0, 40)
	container.BackgroundTransparency = 1
	
	local label = Instance.new("TextLabel", container)
	label.Size = UDim2.new(0.7, 0, 1, 0)
	label.Text = name
	label.TextColor3 = Color3.fromRGB(255,255,255)
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.BackgroundTransparency = 1
	
	local btn = Instance.new("TextButton", container)
	btn.Size = UDim2.new(0, 60, 0, 25)
	btn.Position = UDim2.new(1, -65, 0.5, -12)
	btn.Text = "OFF"
	btn.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
	round(btn)
	
	local active = false
	btn.MouseButton1Click:Connect(function()
		active = not active
		btn.Text = active and "ON" or "OFF"
		btn.BackgroundColor3 = active and Color3.fromRGB(50, 150, 50) or Color3.fromRGB(150, 50, 50)
		callback(active)
	end)
	
	return container
end

local function createSlider(name, parent, min, max, callback)
	local container = Instance.new("Frame", parent)
	container.Size = UDim2.new(1, -20, 0, 50)
	container.BackgroundTransparency = 1
	
	local label = Instance.new("TextLabel", container)
	label.Size = UDim2.new(1, 0, 0, 20)
	label.Text = name .. " [Value]"
	label.TextColor3 = Color3.fromRGB(200, 200, 200)
	label.BackgroundTransparency = 1

	local sliderBG = Instance.new("Frame", container)
	sliderBG.Size = UDim2.new(1, 0, 0, 10)
	sliderBG.Position = UDim2.new(0, 0, 0, 25)
	sliderBG.BackgroundColor3 = Color3.fromRGB(50,50,50)
	round(sliderBG)
	
	local fill = Instance.new("Frame", sliderBG)
	fill.Size = UDim2.new(0.5, 0, 1, 0)
	fill.BackgroundColor3 = Color3.fromRGB(0, 255, 150)
	round(fill)

	-- Lógica básica de clique no slider
	sliderBG.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			local percent = math.clamp((input.Position.X - sliderBG.AbsolutePosition.X) / sliderBG.AbsoluteSize.X, 0, 1)
			fill.Size = UDim2.new(percent, 0, 1, 0)
			local value = math.floor(min + (max - min) * percent)
			label.Text = name .. " [" .. value .. "]"
			callback(value)
		end
	end)
end

-----------------------------------------------------------
-- CRIAÇÃO DAS ABAS
-----------------------------------------------------------

local function loadCategory(cat)
	contentFrame:ClearAllChildren()
	local layout = Instance.new("UIListLayout", contentFrame)
	layout.Padding = UDim.new(0, 10)
	
	if cat == "ESP" then
		createToggle("ESP Master", contentFrame, function(v) print("ESP:", v) end)
		createToggle("ESP Esqueleto", contentFrame, function(v) end)
		createToggle("ESP Distância", contentFrame, function(v) end)
		createToggle("ESP Nome", contentFrame, function(v) end)
	
	elseif cat == "Aimbot" then
		createToggle("Aimbot", contentFrame, function(v) end)
		createToggle("Aim Check", contentFrame, function(v) end)
		createSlider("FOV Size", contentFrame, 10, 100, function(v) end)
		
	elseif cat == "Fly" then
		createToggle("Ativar Fly", contentFrame, function(v) end)
		createToggle("Noclip", contentFrame, function(v) end)
		
	elseif cat == "Speed" then
		createSlider("Nível Speed", contentFrame, 16, 200, function(v) 
			player.Character.Humanoid.WalkSpeed = v 
		end)
	end
end

-- Gerar botões do menu lateral
local cats = {"ESP", "Aimbot", "Fly", "Hitbox", "Speed", "Troll"}
for i, name in ipairs(cats) do
	local b = Instance.new("TextButton", menuFrame)
	b.Size = UDim2.new(1, -10, 0, 35)
	b.Position = UDim2.new(0, 5, 0, (i-1)*40)
	b.Text = name
	b.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
	b.TextColor3 = Color3.fromRGB(255,255,255)
	round(b)
	
	b.MouseButton1Click:Connect(function()
		loadCategory(name)
	end)
end

-----------------------------------------------------------
-- CONTROLES FINAIS
-----------------------------------------------------------

toggleButton.MouseButton1Click:Connect(function()
	mainFrame.Visible = not mainFrame.Visible
end)

closeBtn.MouseButton1Click:Connect(function()
	mainFrame.Visible = false
end)

-- Arrastar Interface (Básico)
local dragging, dragInput, dragStart, startPos
mainFrame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end)

mainFrame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

game:GetService("UserInputService").InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end)
