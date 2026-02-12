-- 🔄 Loading UI
local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "LoadingGUI"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.fromScale(0.4, 0.15)
frame.Position = UDim2.fromScale(0.3, 0.425)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
frame.BorderSizePixel = 0
frame.BackgroundTransparency = 0.1
Instance.new("UICorner", frame)

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.fromScale(1, 0.5)
title.BackgroundTransparency = 1
title.Text = "Loading Script..."
title.TextColor3 = Color3.fromRGB(255,255,255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold

local barBg = Instance.new("Frame", frame)
barBg.Size = UDim2.fromScale(0.9, 0.25)
barBg.Position = UDim2.fromScale(0.05, 0.65)
barBg.BackgroundColor3 = Color3.fromRGB(50,50,50)
barBg.BorderSizePixel = 0
Instance.new("UICorner", barBg)

local bar = Instance.new("Frame", barBg)
bar.Size = UDim2.fromScale(0, 1)
bar.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
bar.BorderSizePixel = 0
Instance.new("UICorner", bar)

-- ⏳ Fake loading
for i = 1, 100 do
    bar.Size = UDim2.fromScale(i/100, 1)
    task.wait(0.015)
end

-- 🌙 FULLBRIGHT (nhìn trong bóng tối)
Lighting.Brightness = 5
Lighting.ClockTime = 14
Lighting.FogEnd = 100000
Lighting.GlobalShadows = false

game:GetService("RunService").RenderStepped:Connect(function()
    Lighting.Brightness = 5
    Lighting.ClockTime = 14
    Lighting.FogEnd = 100000
    Lighting.GlobalShadows = false
end)

-- 🎨 Hitbox
loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/ba859/Mark545/refs/heads/main/Hitbox"
))()

-- 🚀 Wallhop
loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/ba859/Markfffff/refs/heads/main/Wallhop"
))()

task.wait(0.3)
gui:Destroy()
