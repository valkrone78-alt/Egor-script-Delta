--Made by MZ join discord Btw
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

local DEFAULTS = {
    WalkSpeed = 16,
    JumpPower = 50,
    Gravity = 196.2,
    AnimSpeed = 1
}

local egorOn, freezeOn = false, false

-- Improved animation replace: sets ALL walk animations to run animation
local function replaceWalkWithRun(char)
    if not char then return end
    local animate = char:WaitForChild("Animate", 8)
    if not animate then return end
    
    local walk = animate:FindFirstChild("walk")
    local run = animate:FindFirstChild("run")
    
    if walk and run then
        local runAnim = run:FindFirstChildOfClass("Animation")
        if runAnim and runAnim.AnimationId ~= "" then
            local runId = runAnim.AnimationId
            for _, child in ipairs(walk:GetChildren()) do
                if child:IsA("Animation") then
                    child.AnimationId = runId
                end
            end
        end
    end
end

-- Apply on current & future characters
if LocalPlayer.Character then
    task.spawn(replaceWalkWithRun, LocalPlayer.Character)
end
LocalPlayer.CharacterAdded:Connect(function(char)
    task.spawn(function()
        task.wait(0.4)  -- small delay helps with Animate loading
        replaceWalkWithRun(char)
    end)
end)

-- Cleanup old GUI
if LocalPlayer.PlayerGui:FindFirstChild("EgorSimpleUI") then
    LocalPlayer.PlayerGui.EgorSimpleUI:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "EgorSimpleUI"
gui.ResetOnSpawn = false
gui.Parent = LocalPlayer.PlayerGui

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 240, 0, 150)
frame.Position = UDim2.new(0.5, -120, 0.5, -75)
frame.BackgroundColor3 = Color3.fromRGB(28,28,30)
frame.Active = true
frame.Draggable = true
Instance.new("UICorner", frame).CornerRadius = UDim.new(0,12)

local sig = Instance.new("TextLabel", frame)
sig.Size = UDim2.new(1,0,0,18)
sig.Position = UDim2.new(0,0,0,4)
sig.BackgroundTransparency = 1
sig.Text = "created by jonhfoer"
sig.Font = Enum.Font.Gotham
sig.TextSize = 12
sig.TextColor3 = Color3.fromRGB(200,200,200)

local close = Instance.new("TextButton", frame)
close.Size = UDim2.new(0,24,0,24)
close.Position = UDim2.new(1,-30,0,6)
close.Text = "X"
close.Font = Enum.Font.GothamBold
close.TextSize = 14
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = frame.BackgroundColor3
Instance.new("UICorner", close).CornerRadius = UDim.new(0,6)

local function resetAll()
    local char = LocalPlayer.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.WalkSpeed = DEFAULTS.WalkSpeed
            hum.JumpPower = DEFAULTS.JumpPower
            for _, t in ipairs(hum:GetPlayingAnimationTracks()) do
                t:AdjustSpeed(DEFAULTS.AnimSpeed)
            end
        end
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if hrp then
            hrp.Anchored = false
        end
    end
    workspace.Gravity = DEFAULTS.Gravity
    RunService:UnbindFromRenderStep("EgorForce")
end

close.MouseButton1Click:Connect(function()
    resetAll()
    gui:Destroy()
end)

local function makeButton(y)
    local btn = Instance.new("TextButton", frame)
    btn.Size = UDim2.new(0.8,0,0,34)
    btn.Position = UDim2.new(0.1,0,0,y)
    btn.BackgroundColor3 = Color3.fromRGB(45,45,48)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.TextColor3 = Color3.new(1,1,1)
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,8)
    
    btn.MouseEnter:Connect(function()
        btn:TweenSize(UDim2.new(0.85,0,0,38), "Out", "Quad", 0.12, true)
    end)
    btn.MouseLeave:Connect(function()
        btn:TweenSize(UDim2.new(0.8,0,0,34), "Out", "Quad", 0.12, true)
    end)
    
    return btn
end

-- Egor Mode Button
local egorBtn = makeButton(30)
egorBtn.Text = "Egor Mode"

egorBtn.MouseButton1Click:Connect(function()
    egorOn = not egorOn
    egorBtn.Text = egorOn and "Egor: ON" or "Egor Mode"
    
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    
    if egorOn then
        if hum then
            hum.WalkSpeed = 3
        end
        RunService:BindToRenderStep("EgorForce", Enum.RenderPriority.Character.Value + 1, function()
            local c = LocalPlayer.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            if h and h.Health > 0 then
                for _, t in ipairs(h:GetPlayingAnimationTracks()) do
                    t:AdjustSpeed(DEFAULTS.AnimSpeed * 5)
                end
            end
        end)
    else
        if hum then
            hum.WalkSpeed = DEFAULTS.WalkSpeed
        end
        RunService:UnbindFromRenderStep("EgorForce")
    end
end)

-- Freeze Mode Button
local freezeBtn = makeButton(80)
freezeBtn.Text = "Freeze Mode"

freezeBtn.MouseButton1Click:Connect(function()
    freezeOn = not freezeOn
    freezeBtn.Text = freezeOn and "Freeze: ON" or "Freeze Mode"
    
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then
        hrp.Anchored = freezeOn
    end
end)

-- Re-apply states on respawn
LocalPlayer.CharacterAdded:Connect(function(char)
    local hum = char:WaitForChild("Humanoid", 10)
    local hrp = char:WaitForChild("HumanoidRootPart", 10)
    
    task.wait(0.5)  -- let character fully load
    
    -- Re-apply animation replace
    replaceWalkWithRun(char)
    
    -- Re-apply egor mode if it was on
    if egorOn and hum then
        hum.WalkSpeed = 3
        -- the renderstep is already bound globally, no need to re-bind
    end
    
    -- Re-apply freeze if it was on
    if freezeOn and hrp then
        hrp.Anchored = true
    end
end)

-- Initial apply if character already exists
if LocalPlayer.Character then
    local char = LocalPlayer.Character
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if freezeOn and hrp then
        hrp.Anchored = true
    end
end
