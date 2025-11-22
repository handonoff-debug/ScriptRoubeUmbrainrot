--== GUI PRINCIPAL ==--
local gui = Instance.new("ScreenGui", game.CoreGui)

--== BOTÃO FLUTUANTE ==--
local DragButton = Instance.new("TextButton", gui)
DragButton.Size = UDim2.new(0, 120, 0, 40)
DragButton.Position = UDim2.new(0.4, 0, 0.1, 0)
DragButton.Text = "ADMIN PANEL"
DragButton.BackgroundColor3 = Color3.fromRGB(40,40,40)
DragButton.TextColor3 = Color3.fromRGB(255,255,255)
DragButton.Active = true
DragButton.Draggable = true

--== PAINEL PRINCIPAL ==--
local Panel = Instance.new("Frame", gui)
Panel.Size = UDim2.new(0, 400, 0, 300)
Panel.Position = UDim2.new(0.3, 0, 0.25, 0)
Panel.BackgroundColor3 = Color3.fromRGB(60,60,60)
Panel.Visible = false
Panel.Active = true
Panel.Draggable = true -- mover painel

--== TÍTULO ==--
local Title = Instance.new("TextLabel", Panel)
Title.Size = UDim2.new(1, -40, 0, 40)
Title.Position = UDim2.new(0,0,0,0)
Title.BackgroundColor3 = Color3.fromRGB(50,50,50)
Title.Text = "ADMIN PANEL"
Title.TextScaled = true
Title.TextColor3 = Color3.fromRGB(255,255,255)

--== BOTÃO DE FECHAR ==--
local Close = Instance.new("TextButton", Panel)
Close.Size = UDim2.new(0,40,0,40)
Close.Position = UDim2.new(1,-40,0,0)
Close.BackgroundColor3 = Color3.fromRGB(160,50,50)
Close.Text = "X"
Close.TextScaled = true
Close.TextColor3 = Color3.new(1,1,1)

Close.MouseButton1Click:Connect(function()
    Panel.Visible = false
end)

--== ÁREA AMARELA ==--
local YellowArea = Instance.new("Frame", Panel)
YellowArea.Size = UDim2.new(0.45, 0, 0.7, 0)
YellowArea.Position = UDim2.new(0.03, 0, 0.25, 0)
YellowArea.BackgroundColor3 = Color3.fromRGB(255,220,50)

--== LISTA DE JOGADORES ==--
local PlayerList = Instance.new("Frame", Panel)
PlayerList.Size = UDim2.new(0.45, 0, 0.7, 0)
PlayerList.Position = UDim2.new(0.52, 0, 0.25, 0)
PlayerList.BackgroundColor3 = Color3.fromRGB(40,40,40)

local UIList = Instance.new("UIListLayout", PlayerList)
UIList.Padding = UDim.new(0,5)

local SelectedTarget = nil

local function UpdatePlayers()
    PlayerList:ClearAllChildren()
    local UIList = Instance.new("UIListLayout", PlayerList)

    for _, plr in ipairs(game.Players:GetPlayers()) do
        local btn = Instance.new("TextButton", PlayerList)
        btn.Size = UDim2.new(1, -10, 0, 30)
        btn.BackgroundColor3 = Color3.fromRGB(80,80,80)
        btn.TextColor3 = Color3.new(1,1,1)
        btn.Text = plr.Name

        btn.MouseButton1Click:Connect(function()
            SelectedTarget = plr
            btn.BackgroundColor3 = Color3.fromRGB(0,150,255)
        end)
    end
end

game.Players.PlayerAdded:Connect(UpdatePlayers)
game.Players.PlayerRemoving:Connect(UpdatePlayers)
UpdatePlayers()

--== BOTÃO FLING ==--
local BtnFling = Instance.new("TextButton", YellowArea)
BtnFling.Size = UDim2.new(1, -20, 0, 50)
BtnFling.Position = UDim2.new(0, 10, 0, 10)
BtnFling.BackgroundColor3 = Color3.fromRGB(240,160,20)
BtnFling.TextColor3 = Color3.fromRGB(0,0,0)
BtnFling.TextScaled = true
BtnFling.Text = "FLING"

--== BOTÃO PESO ==--
local BtnPeso = Instance.new("TextButton", YellowArea)
BtnPeso.Size = UDim2.new(1, -20, 0, 50)
BtnPeso.Position = UDim2.new(0, 10, 0, 70)
BtnPeso.BackgroundColor3 = Color3.fromRGB(240,160,20)
BtnPeso.TextColor3 = Color3.fromRGB(0,0,0)
BtnPeso.TextScaled = true
BtnPeso.Text = "PESO"

---------------------------------------------
-- FUNÇÃO FLING
---------------------------------------------
local function flingPlayer(target)
    local lp = game.Players.LocalPlayer
    local char = lp.Character
    local hrp = char:FindFirstChild("HumanoidRootPart")

    if not target or not target.Character then return end
    local thrp = target.Character:FindFirstChild("HumanoidRootPart")

    if thrp then
        hrp.CFrame = thrp.CFrame
        task.wait(0.1)
        hrp.Velocity = Vector3.new(0,9999,0)
    end
end

BtnFling.MouseButton1Click:Connect(function()
    if SelectedTarget then 
        flingPlayer(SelectedTarget)
    end
end)

---------------------------------------------
-- FUNÇÃO PESO
---------------------------------------------
BtnPeso.MouseButton1Click:Connect(function()
    if SelectedTarget and SelectedTarget.Character and SelectedTarget.Character:FindFirstChild("HumanoidRootPart") then
        SelectedTarget.Character.HumanoidRootPart.Anchored = true
    end
end)

---------------------------------------------
-- ABRIR O PAINEL
---------------------------------------------
DragButton.MouseButton1Click:Connect(function()
    Panel.Visible = not Panel.Visible
end)
