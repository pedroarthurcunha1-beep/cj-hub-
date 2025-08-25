# cj-hub--- CJ Hub Pro — Safe Demo (Roblox Studio)
-- LocalScript intended for use in StarterPlayerScripts or StarterGui while developing.
-- USAGE WARNING: Use only in your own games / Studio Play. Do NOT use this to cheat or exploit other players.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local CollectionService = game:GetService("CollectionService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Helper to wait for character/humanoid after respawn
local function getCharacterAndHumanoid()
    local char = player.Character or player.CharacterAdded:Wait()
    local humanoid = char:WaitForChild("Humanoid")
    return char, humanoid
end

local character, humanoid = getCharacterAndHumanoid()
player.CharacterAdded:Connect(function(char)
    character = char
    humanoid = char:WaitForChild("Humanoid")
end)

-- Create ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CJHubPro_SafeDemo"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- Main frame
local frame = Instance.new("Frame")
frame.Name = "MainFrame"
frame.Size = UDim2.new(0, 320, 0, 230)
frame.Position = UDim2.new(0.05, 0, 0.2, 0)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 0
frame.Parent = screenGui
frame.Active = true

-- Title bar (for dragging)
local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 28)
titleBar.BackgroundColor3 = Color3.fromRGB(20,20,20)
titleBar.BorderSizePixel = 0
titleBar.Parent = frame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -8, 1, 0)
titleLabel.Position = UDim2.new(0, 4, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "CJ Hub Pro — Safe Demo"
titleLabel.TextColor3 = Color3.fromRGB(220,220,220)
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.TextSize = 14
titleLabel.Parent = titleBar

-- Draggable logic
local dragging = false
local dragStart = nil
local startPos = nil

local function onInputBegan(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end

local function onInputChanged(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end

titleBar.InputBegan:Connect(onInputBegan)
titleBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        onInputChanged(input)
    end
end)

-- UI helper
local function makeLabel(parent, text, posY)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(0, 150, 0, 24)
    lbl.Position = UDim2.new(0, 8, 0, posY)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = Color3.fromRGB(220,220,220)
    lbl.Font = Enum.Font.SourceSans
    lbl.TextSize = 14
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent
    return lbl
end

local function makeTextbox(parent, default, posY)
    local tb = Instance.new("TextBox")
    tb.Size = UDim2.new(0, 80, 0, 24)
    tb.Position = UDim2.new(0, 160, 0, posY)
    tb.Text = tostring(default)
    tb.ClearTextOnFocus = false
    tb.BackgroundColor3 = Color3.fromRGB(45,45,45)
    tb.TextColor3 = Color3.fromRGB(230,230,230)
    tb.Font = Enum.Font.SourceSans
    tb.TextSize = 14
    tb.Parent = parent
    return tb
end

local posY = 36
-- WalkSpeed controls
makeLabel(frame, "WalkSpeed (local):", posY)
local walkspeedBox = makeTextbox(frame, humanoid.WalkSpeed, posY)
local walkspeedApply = Instance.new("TextButton")
walkspeedApply.Size = UDim2.new(0, 60, 0, 24)
walkspeedApply.Position = UDim2.new(0, 250, 0, posY)
walkspeedApply.Text = "Apply"
walkspeedApply.Font = Enum.Font.SourceSansBold
walkspeedApply.TextSize = 14
walkspeedApply.BackgroundColor3 = Color3.fromRGB(70,130,180)
walkspeedApply.TextColor3 = Color3.fromRGB(255,255,255)
walkspeedApply.Parent = frame

posY = posY + 34
-- JumpPower controls
makeLabel(frame, "JumpPower (local):", posY)
local jumppowerBox = makeTextbox(frame, humanoid.JumpPower or 50, posY)
local jumppowerApply = Instance.new("TextButton")
jumppowerApply.Size = UDim2.new(0, 60, 0, 24)
jumppowerApply.Position = UDim2.new(0, 250, 0, posY)
jumppowerApply.Text = "Apply"
jumppowerApply.Font = Enum.Font.SourceSansBold
jumppowerApply.TextSize = 14
jumppowerApply.BackgroundColor3 = Color3.fromRGB(70,130,180)
jumppowerApply.TextColor3 = Color3.fromRGB(255,255,255)
jumppowerApply.Parent = frame

posY = posY + 34
-- Jump boost toggle
local jumpBoostLabel = makeLabel(frame, "Jump Boost (toggle):", posY)
local jumpBoostToggle = Instance.new("TextButton")
jumpBoostToggle.Size = UDim2.new(0, 120, 0, 28)
jumpBoostToggle.Position = UDim2.new(0, 160, 0, posY)
jumpBoostToggle.Text = "OFF"
jumpBoostToggle.Font = Enum.Font.SourceSansBold
jumpBoostToggle.TextSize = 14
jumpBoostToggle.BackgroundColor3 = Color3.fromRGB(80,80,80)
jumpBoostToggle.TextColor3 = Color3.fromRGB(255,255,255)
jumpBoostToggle.Parent = frame

local jumpBoostEnabled = false
local jumpBoostValue = 100
local originalJumpPower = humanoid.JumpPower or 50

jumpBoostToggle.MouseButton1Click:Connect(function()
    jumpBoostEnabled = not jumpBoostEnabled
    if jumpBoostEnabled then
        jumpBoostToggle.Text = "ON"
        jumpBoostToggle.BackgroundColor3 = Color3.fromRGB(34,139,34)
        if humanoid then
            humanoid.JumpPower = jumpBoostValue
        end
    else
        jumpBoostToggle.Text = "OFF"
        jumpBoostToggle.BackgroundColor3 = Color3.fromRGB(80,80,80)
        if humanoid then
            humanoid.JumpPower = originalJumpPower
        end
    end
end)

-- Hook demo (visual only)
posY = posY + 44
local hookLabel = makeLabel(frame, "Hook (visual demo):", posY)
local hookButton = Instance.new("TextButton")
hookButton.Size = UDim2.new(0, 120, 0, 28)
hookButton.Position = UDim2.new(0, 160, 0, posY)
hookButton.Text = "Spawn Hook"
hookButton.Font = Enum.Font.SourceSansBold
hookButton.TextSize = 14
hookButton.BackgroundColor3 = Color3.fromRGB(160,82,45)
hookButton.TextColor3 = Color3.fromRGB(255,255,255)
hookButton.Parent = frame

local function createHookVisual()
    if not character or not character:FindFirstChild("Head") then return end
    local head = character.Head
    -- Create or find a target part called HookTarget (local demo only)
    local target = workspace:FindFirstChild("CJHookTarget")
    if not target then
        target = Instance.new("Part")
        target.Name = "CJHookTarget"
        target.Size = Vector3.new(1,1,1)
        target.Anchored = true
        target.CanCollide = false
        target.Position = head.Position + (head.CFrame.LookVector *
