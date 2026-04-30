--[[
    UNIVERSAL SHOOTER GUI - DELTA EXECUTOR
    Nota: Funções como "Magic Bullet" e "Kill" dependem de vulnerabilidades específicas do jogo (Remotes).
--]]

local Library = {}
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- Configurações Iniciais
local Toggles = {
    Aimbot = false,
    AimCheck = false,
    AimLock = false,
    MagicBullet = false,
    EspBox = false,
    EspSkeleton = false,
    Fly = false,
    NoClip = false,
    Hitbox = false
}

local Config = {
    FovSize = 100,
    SpeedValue = 16,
    HitboxSize = 2
}

-- Criando a Interface Principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "UniversalShooterGUI"
ScreenGui.Parent = game.CoreGui
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Botão de Abrir/Minimizar (Floating Button)
local OpenBtn = Instance.new("TextButton")
OpenBtn.Size = UDim2.new(0, 50, 0, 50)
OpenBtn.Position = UDim2.new(0, 10, 0.5, 0)
OpenBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
OpenBtn.Text = "MENU"
OpenBtn.TextColor3 = Color3.new(1, 1, 1)
OpenBtn.Parent = ScreenGui

-- Frame Principal
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 500, 0, 350)
MainFrame.Position = UDim2.new(0.5, -250, 0.5, -175)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.Visible = false
MainFrame.Parent = ScreenGui

-- Divisão da GUI (Direita: Categorias | Esquerda: Opções)
local RightMenu = Instance.new("ScrollingFrame")
RightMenu.Size = UDim2.new(0, 150, 1, 0)
RightMenu.Position = UDim2.new(1, -150, 0, 0)
RightMenu.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
RightMenu.Parent = MainFrame

local LeftContent = Instance.new("Frame")
LeftContent.Size = UDim2.new(1, -155, 1, 0)
LeftContent.Position = UDim2.new(0, 0, 0, 0)
LeftContent.BackgroundTransparency = 1
LeftContent.Parent = MainFrame

local UIList = Instance.new("UIListLayout")
UIList.Parent = RightMenu
UIList.Padding = UDim.new(0, 5)

-- Função para criar botões de alternância (Toggle)
function createToggle(name, parent, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 35)
    btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    btn.Text = name
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Parent = parent
    
    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(0, 200, 100) or Color3.fromRGB(40, 40, 40)
        callback(state)
    end)
end

-- Lógica das Abas
local function clearLeft()
    for _, child in pairs(LeftContent:GetChildren()) do
        child:Destroy()
    end
end

-- Funções de Categoria
local Categories = {
    ["ESP"] = function()
        createToggle("ESP Box (Team Color)", LeftContent, function(v) Toggles.EspBox = v end)
        createToggle("ESP Skeleton", LeftContent, function(v) Toggles.EspSkeleton = v end)
        createToggle("ESP Distance", LeftContent, function(v) end)
    end,
    
    ["AIMBOT"] = function()
        createToggle("Aimbot", LeftContent, function(v) Toggles.Aimbot = v end)
        createToggle("Aim Check (Team)", LeftContent, function(v) Toggles.AimCheck = v end)
        createToggle("Aim Lock (Wall)", LeftContent, function(v) Toggles.AimLock = v end)
        createToggle("Magic Bullet", LeftContent, function(v) Toggles.MagicBullet = v end)
    end,
    
    ["FLY"] = function()
        createToggle("Fly", LeftContent, function(v) Toggles.Fly = v end)
        createToggle("NoClip", LeftContent, function(v) Toggles.NoClip = v end)
    end,

    ["HITBOX"] = function()
        createToggle("Expand Hitbox", LeftContent, function(v) 
            Toggles.Hitbox = v
            if v then
                for _, p in pairs(Players:GetPlayers()) do
                    if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                        p.Character.HumanoidRootPart.Size = Vector3.new(10, 10, 10)
                        p.Character.HumanoidRootPart.Transparency = 0.7
                    end
                end
            end
        end)
    end
}

-- Criar Botões de Categoria no Menu Direito
for name, func in pairs(Categories) do
    local catBtn = Instance.new("TextButton")
    catBtn.Size = UDim2.new(1, 0, 0, 40)
    catBtn.Text = name
    catBtn.Parent = RightMenu
    catBtn.MouseButton1Click:Connect(function()
        clearLeft()
        func()
    end)
end

-- Funcionalidade do Botão de Abrir/Fechar
OpenBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

-- Loop de Aimbot Simples (Foco na Cabeça)
RunService.RenderStepped:Connect(function()
    if Toggles.Aimbot then
        local closestPlayer = nil
        local shortestDistance = math.huge
        
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") then
                -- Checagem de Time
                if Toggles.AimCheck and player.Team == LocalPlayer.Team then continue end
                
                local pos, onScreen = Camera:WorldToViewportPoint(player.Character.Head.Position)
                if onScreen then
                    local mag = (Vector2.new(pos.X, pos.Y) - Vector2.new(Mouse.X, Mouse.Y)).Magnitude
                    if mag < shortestDistance then
                        closestPlayer = player
                        shortestDistance = mag
                    end
                end
            end
        end
        
        if closestPlayer then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, closestPlayer.Character.Head.Position)
        end
    end
end)

-- Loop de NoClip
RunService.Stepped:Connect(function()
    if Toggles.NoClip and LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

print("Script Carregado com Sucesso!")
