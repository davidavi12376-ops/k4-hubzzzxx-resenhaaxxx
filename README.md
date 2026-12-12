--====================================================================
-- K4HUB LITE | Silent Aim + Gamepasses + Defesa + Toys Aura + Pallets + Auto Clutch + Lock Pallet
--====================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ContextActionService = game:GetService("ContextActionService")
local StarterGui = game:GetService("StarterGui")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

local localPlayer = Players.LocalPlayer
local gethui = gethui or get_hidden_gui or function() return CoreGui end

--// AUTOCURA: nunca mais travar ao rodar de novo --------------------
local env = getgenv and getgenv() or _G
pcall(function()
    if env.K4LiteRunning and env.K4Lite and env.K4Lite.Unload then
        env.K4Lite.Unload()
    end
end)
local function CleanupOrphans()
    pcall(function()
        local containers = { gethui(), CoreGui }
        local pg = localPlayer:FindFirstChild("PlayerGui")
        if pg then table.insert(containers, pg) end
        for _, container in ipairs(containers) do
            for _, name in ipairs({ "K4LiteMenu", "K4LiteFOV" }) do
                local old = container:FindFirstChild(name)
                if old then old:Destroy() end
            end
        end
    end)
end
CleanupOrphans()
env.K4LiteRunning = true

--// TUDO RODA DENTRO DE PCALL: se algo der erro, você vai VER o erro
local __ok, __err = pcall(function()

local unloaded = false
local connections = {}
local function track(c) table.insert(connections, c) return c end

local function Notify(text)
    pcall(function() StarterGui:SetCore("SendNotification", { Title = "K4HUB Lite", Text = text, Duration = 4 }) end)
end

local function Char(player)
    player = player or localPlayer
    local character = player and player.Character
    if not character then return end
    local root = character:FindFirstChild("realHrp") or character:FindFirstChild("HumanoidRootPart")
    return character, root, character:FindFirstChild("Humanoid")
end

--====================================================================
-- SILENT AIM
--====================================================================
local Config = { Enabled = false, ShowFOV = false, IgnoreWhitelisted = true, TargetsOnly = false, Radius = 250, HitboxSize = 10 }
local Whitelisted, SelectedTargets = {}, {}
local State = { Players = setmetatable({}, { __mode = "k" }), RaycastActive = false }
local onStatus = function() end

local fovGui = Instance.new("ScreenGui")
fovGui.Name = "K4LiteFOV" fovGui.IgnoreGuiInset = true fovGui.ResetOnSpawn = false fovGui.Parent = gethui()
local circle = Instance.new("Frame")
circle.BackgroundTransparency = 1 circle.Visible = false
circle.AnchorPoint = Vector2.new(0.5, 0.5) circle.Position = UDim2.fromScale(0.5, 0.5) circle.Parent = fovGui
local cStroke = Instance.new("UIStroke", circle)
cStroke.Color = Color3.new(1, 1, 1) cStroke.Transparency = 0.15
Instance.new("UICorner", circle).CornerRadius = UDim.new(1, 0)

local function IsTarget(player)
    return player and player ~= localPlayer
        and not (Config.IgnoreWhitelisted and Whitelisted[player])
        and (not Config.TargetsOnly or SelectedTargets[player])
end
local function UpdateFOV()
    circle.Size = UDim2.fromOffset(Config.Radius * 2, Config.Radius * 2)
    circle.Visible = not unloaded and Config.Enabled and State.RaycastActive and Config.ShowFOV
end
local function ApplyPlayer(player)
    if player == localPlayer then return end
    local _, root = Char(player)
    local saved = State.Players[player]
    local should = Config.Enabled and not State.RaycastActive and IsTarget(player)
    if saved and (not should or saved.Root ~= root) then
        if saved.Root.Parent then
            saved.Root.Size = saved.Size saved.Root.CustomPhysicalProperties = saved.Physics saved.Root.CanCollide = saved.CanCollide
        end
        State.Players[player] = nil saved = nil
    end
    if not root or not should then return end
    if not saved then State.Players[player] = { Root = root, Size = root.Size, Physics = root.CustomPhysicalProperties, CanCollide = root.CanCollide } end
    local s = Config.HitboxSize
    if State.Size ~= s then
        State.Size = s State.HitboxSize = Vector3.new(s, s, s) State.Phys = PhysicalProperties.new(2.8 / s ^ 3, 0.3, 0.5, 1, 1)
    end
    root.Size = State.HitboxSize root.CustomPhysicalProperties = State.Phys root.CanCollide = false
end
local function Refresh()
    for _, p in ipairs(Players:GetPlayers()) do ApplyPlayer(p) end
    UpdateFOV() onStatus()
end
local function GetSilentAimHit(maxDist, params, origin)
    local cam = workspace.CurrentCamera
    if not cam or type(maxDist) ~= "number" or maxDist <= 0 then return end
    origin = origin or cam.CFrame.Position
    local center = cam.ViewportSize / 2
    local best, bestHit = Config.Radius ^ 2, nil
    for _, p in ipairs(Players:GetPlayers()) do
        if IsTarget(p) then
            local character, root, hum = Char(p)
            if root and hum and hum.Health > 0 then
                local sp, on = cam:WorldToViewportPoint(root.Position)
                if on then
                    local dx, dy = sp.X - center.X, sp.Y - center.Y
                    local sd = dx * dx + dy * dy
                    local to = root.Position - origin
                    local mag = to.Magnitude
                    if sd <= best and mag > 0.001 and mag <= maxDist + root.Size.Magnitude / 2 then
                        local hit = workspace:Raycast(origin, to.Unit * math.min(maxDist, mag + root.Size.Magnitude / 2), params)
                        if hit and hit.Instance:IsDescendantOf(character) then best, bestHit = sd, hit end
                    end
                end
            end
        end
    end
    return bestHit
end
local function SetSilentAim(enabled)
    enabled = enabled and not unloaded
    Config.Enabled = enabled
    if enabled then State.Failed = nil end
    if unloaded then
        local patch = State.Patch
        if patch and getrawmetatable then
            local ok, mt = pcall(getrawmetatable, game)
            if ok and mt.__namecall == patch.Wrapper then pcall(hookmetamethod, game, "__namecall", patch.Original) end
        end
        State.Patch = nil
    elseif not State.Patch and type(hookmetamethod) == "function" and type(getnamecallmethod) == "function" then
        local patch = {}
        local function wrapper(self, ...)
            local args = table.pack(...)
            if unloaded or not Config.Enabled or not State.RaycastActive or self ~= workspace
                or getnamecallmethod() ~= "Raycast" or (checkcaller and checkcaller()) then
                return patch.Original(self, ...)
            end
            local origin, direction, params = ...
            local cam = workspace.CurrentCamera
            if not cam or typeof(origin) ~= "Vector3" or typeof(direction) ~= "Vector3" or direction.Magnitude <= 0
                or (origin - cam.CFrame.Position).Magnitude >= 0.1
                or direction.Unit:Dot(cam.CFrame.LookVector) <= 0.999 then
                return patch.Original(self, table.unpack(args, 1, args.n))
            end
            local ok, cs = pcall(getcallingscript)
            if ok and cs and cs.Name ~= "GrabbingScript" and cs.Name ~= "RaycastModule" then
                return patch.Original(self, table.unpack(args, 1, args.n))
            end
            local ok2, hit = pcall(GetSilentAimHit, direction.Magnitude, params, origin)
            if ok2 and hit then return hit end
            if not ok2 then State.Failed = true State.RaycastActive = false State.Dirty = true end
            return workspace.Raycast(self, table.unpack(args, 1, args.n))
        end
        if newcclosure then wrapper = newcclosure(wrapper) end
        patch.Wrapper = wrapper
        local ok, original = pcall(hookmetamethod, game, "__namecall", wrapper)
        if ok and type(original) == "function" then patch.Original = original State.Patch = patch end
    end
    State.RaycastActive = not unloaded and State.Patch ~= nil and not State.Failed
    Refresh()
end
track(RunService.Heartbeat:Connect(function() if State.Dirty then State.Dirty = nil Refresh() end end))
local function TrackPlayer(p)
    track(p.CharacterAdded:Connect(function(c)
        if unloaded or not Config.Enabled then return end
        if c:WaitForChild("HumanoidRootPart", 5) and not unloaded then ApplyPlayer(p) end
    end))
end
for _, p in ipairs(Players:GetPlayers()) do TrackPlayer(p) end
track(Players.PlayerAdded:Connect(TrackPlayer))
track(Players.PlayerRemoving:Connect(function(p) State.Players[p] = nil Whitelisted[p] = nil SelectedTargets[p] = nil end))

--====================================================================
-- GAMEPASSES
--====================================================================
local FR = { Enabled = false }
local function SetFurtherReach(arg)
    local on = arg and not unloaded
    if FR.Enabled == on then return true end
    if on then
        local gpEvents = ReplicatedStorage:FindFirstChild("GamepassEvents")
        local menuToys = ReplicatedStorage:FindFirstChild("MenuToys")
        local notifier = gpEvents and gpEvents:FindFirstChild("FurtherReachBoughtNotifier")
        local ltEvent = menuToys and menuToys:FindFirstChild("LimitedTimeToyEvent")
        local farther = localPlayer:FindFirstChild("FartherReach")
        if not (notifier and notifier:IsA("RemoteEvent") and ltEvent and ltEvent:IsA("RemoteEvent")) or (farther and not farther:IsA("BoolValue")) then
            Notify("Further Reach indisponível.") return false
        end
        FR.Enabled, FR.Notifier, FR.Event, FR.Events, FR.Toys = true, notifier, ltEvent, gpEvents, menuToys
        local line = farther or Instance.new("BoolValue")
        FR.Line = line FR.LineValue = farther and farther.Value
        line.Name = "FartherReach" line.Value = true line.Parent = localPlayer
        notifier.Parent = workspace ltEvent.Name = "FurtherReachBoughtNotifier" ltEvent.Parent = gpEvents
        local conn
        local function onChar(character)
            if not conn.Connected or unloaded then return end
            local gs = character and character:WaitForChild("GrabbingScript", 5)
            if not (conn.Connected and not unloaded and character == localPlayer.Character and gs and gs.Parent == character and gs:IsA("LocalScript")) then return end
            if FR.Script then FR.Script:Disconnect() end
            local function fire()
                if conn.Connected and not unloaded and character == localPlayer.Character and gs.Parent == character and gs.Enabled and ltEvent.Parent then
                    ltEvent:FireServer()
                end
            end
            gs.Enabled = false gs.Enabled = true
            FR.Script = gs:GetPropertyChangedSignal("Enabled"):Connect(function() if gs.Enabled then task.delay(1, fire) end end)
            task.delay(1, fire)
        end
        conn = localPlayer.CharacterAdded:Connect(onChar) FR.Connection = conn
        task.spawn(onChar, localPlayer.Character)
    else
        FR.Enabled = false
        if FR.Connection then FR.Connection:Disconnect() end
        if FR.Script then FR.Script:Disconnect() end
        if FR.Line and FR.Line.Parent then if FR.LineValue == nil then FR.Line:Destroy() else FR.Line.Value = FR.LineValue end end
        if FR.Event and FR.Event.Parent and FR.Toys and FR.Toys.Parent then FR.Event.Name = "LimitedTimeToyEvent" FR.Event.Parent = FR.Toys end
        if FR.Notifier and FR.Notifier.Parent and FR.Events and FR.Events.Parent then FR.Notifier.Parent = FR.Events end
        FR.Connection, FR.Script, FR.Line, FR.Event, FR.Notifier = nil, nil, nil, nil, nil
        local gs = localPlayer.Character and localPlayer.Character:FindFirstChild("GrabbingScript")
        if gs and gs:IsA("LocalScript") then gs.Enabled = false gs.Enabled = true end
    end
    local gp = workspace:FindFirstChild("GrabParts")
    if gp then gp:Destroy() end
    return true
end

local Palettes = {
    Rainbow = { {255,0,0},{255,165,0},{255,255,0},{0,255,0},{0,255,255},{0,0,255},{170,0,255},{255,255,255},{255,255,255} },
    Fire    = { {255,0,0},{255,50,0},{255,110,0},{255,170,0},{255,225,0},{255,170,0},{255,110,0},{255,50,0},{255,255,255} },
    Ocean   = { {0,40,120},{0,90,180},{0,150,220},{0,210,255},{120,240,255},{0,210,255},{0,150,220},{0,90,180},{255,255,255} },
    Neon    = { {255,0,200},{0,255,255},{255,0,200},{0,255,255},{255,0,200},{0,255,255},{255,0,200},{0,255,255},{255,255,255} },
    Pastel  = { {255,179,186},{255,223,186},{255,255,186},{186,255,201},{186,225,255},{218,186,255},{255,186,240},{255,255,255},{255,255,255} },
}
local PaletteNames = { "Rainbow", "Fire", "Ocean", "Neon", "Pastel", "Animated" }
local Gradient = { Enabled = false, Palette = "Rainbow", Delay = 0.5 }
local function GradientColors()
    if Gradient.Palette == "Animated" then
        local t = tick() * 0.25
        local c = {}
        for i = 1, 8 do c[i] = Color3.fromHSV((t + (i - 1) / 8) % 1, 1, 1) end
        c[9] = Color3.new(1, 1, 1) return c
    end
    local c = {}
    for i, v in ipairs(Palettes[Gradient.Palette]) do c[i] = Color3.fromRGB(v[1], v[2], v[3]) end
    return c
end
local function SetGradient(on)
    Gradient.Enabled = on and not unloaded
    if not Gradient.Enabled then return end
    task.spawn(function()
        while Gradient.Enabled and not unloaded do
            local ev = ReplicatedStorage:FindFirstChild("DataEvents") and ReplicatedStorage.DataEvents:FindFirstChild("UpdateLineColorsEvent")
            if ev then
                local c = GradientColors()
                local kp = {}
                for i = 1, 9 do kp[i] = ColorSequenceKeypoint.new((i - 1) / 8, c[i]) end
                ev:FireServer(ColorSequence.new(kp), c[1], c[2], c[3], c[4], c[5], c[6], c[7], c[8], c[9])
            end
            task.wait(Gradient.Delay)
        end
    end)
end

local Escape = { Enabled = false, Time = 3 }
task.spawn(function()
    local isHeldFR = localPlayer:WaitForChild("IsHeld", 30)
    if not isHeldFR or unloaded then return end
    track(isHeldFR:GetPropertyChangedSignal("Value"):Connect(function()
        if not (isHeldFR.Value and Escape.Enabled) then return end
        local heldTimer = localPlayer:FindFirstChild("HeldTimer")
        local ce = ReplicatedStorage:FindFirstChild("CharacterEvents")
        local struggle = ce and ce:FindFirstChild("Struggle")
        local pg = localPlayer:FindFirstChild("PlayerGui")
        local cg = pg and pg:FindFirstChild("ControlsGui")
        local escapeFrame = cg and cg:FindFirstChild("PCFrame") and cg.PCFrame:FindFirstChild("Escape")
        if not (heldTimer and struggle) then return end
        local untilT = tick() + Escape.Time + 1
        while isHeldFR.Value and Escape.Enabled and not unloaded and task.wait() do
            local v = math.floor(untilT - tick())
            if v <= 0 then heldTimer.Value = 0 if escapeFrame then escapeFrame.Visible = true end
            else heldTimer.Value = v end
            if v <= 0 and UIS:IsKeyDown(Enum.KeyCode.Space) then
                struggle:FireServer(localPlayer)
                ContextActionService:UnbindAction("Escape") ContextActionService:UnbindAction("JumpRemover")
            end
        end
        if escapeFrame then escapeFrame.Visible = false end
    end))
end)

--====================================================================
-- CÂMERA / FOV
--====================================================================
local Cam = { Enabled = false, FOV = 70, Zoom = false, ZoomFOV = 30, Original = nil }
track(RunService.RenderStepped:Connect(function()
    local cam = workspace.CurrentCamera
    if not cam or unloaded then return end
    if Cam.Enabled or Cam.Zoom then
        Cam.Original = Cam.Original or cam.FieldOfView
        local target = Cam.Zoom and Cam.ZoomFOV or Cam.FOV
        cam.FieldOfView = cam.FieldOfView + (target - cam.FieldOfView) * 0.25
    elseif Cam.Original then
        cam.FieldOfView = Cam.Original Cam.Original = nil
    end
end))

--====================================================================
-- DEFESA / INVENCIBILIDADE / TELEPORT
--====================================================================
local UIRef = {}
local function Remote(folder, name, noSuffix)
    local f = ReplicatedStorage:WaitForChild(folder .. (noSuffix and "" or "Events"), 5)
    return f and f:WaitForChild(name, 5)
end
local R = {
    SetNetworkOwner = Remote("Grab", "SetNetworkOwner"),
    StickyPartEvent = Remote("Player", "StickyPartEvent"),
    SpawnToy = Remote("MenuToys", "SpawnToyRemoteFunction", true),
    DestroyToy = Remote("MenuToys", "DestroyToy", true),
    Struggle = Remote("Character", "Struggle"),
    RagdollRemote = Remote("Character", "RagdollRemote"),
    DestroyGrabLine = Remote("Grab", "DestroyGrabLine"),
}
local function SafeFire(remote, ...) if remote then remote:FireServer(...) end end

local isHeld = localPlayer:WaitForChild("IsHeld", 10)
local inPlot = localPlayer:WaitForChild("InPlot", 10)
local inOwnedPlot = localPlayer:WaitForChild("InOwnedPlot", 10)

local function MyInventory()
    if inOwnedPlot and inOwnedPlot.Value then
        local plots, items = workspace:FindFirstChild("Plots"), workspace:FindFirstChild("PlotItems")
        if plots and items then
            for _, plot in ipairs(plots:GetChildren()) do
                local sign = plot:FindFirstChild("PlotSign")
                local owners = sign and sign:FindFirstChild("ThisPlotsOwners")
                if owners then
                    for _, o in ipairs(owners:GetChildren()) do
                        if o:IsA("StringValue") and o.Value == localPlayer.Name then return items:FindFirstChild(plot.Name) end
                    end
                end
            end
        end
    end
    return workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
end

local function ResetVelocity(p) if p and p:IsA("BasePart") then p.AssemblyLinearVelocity = Vector3.zero p.AssemblyAngularVelocity = Vector3.zero end end
local function TP(part, cf) if part and part:IsA("BasePart") then part.CFrame = cf ResetVelocity(part) end end

local LightPhys = PhysicalProperties.new(0.01, 0.01, 0.01, 0.01, 0.01)
local function ToggleCollisions(model, canCollide, keepLimb, light)
    if canCollide == nil then canCollide = false end
    local phys = light and LightPhys or nil
    for _, c in ipairs(model:GetChildren()) do
        if c:IsA("BasePart") then
            if canCollide and (c.Name == "Torso" or c.Name == "Head") then
                if c.CanCollide ~= canCollide then c.CanCollide = canCollide end
            elseif not canCollide then
                if c.CanCollide then c.CanCollide = false end
                if not keepLimb then
                    local rl = c:FindFirstChild("RagdollLimbPart")
                    if rl and rl.CanCollide then rl.CanCollide = false end
                end
            end
            if c.Name ~= "HumanoidRootPart" and c.CustomPhysicalProperties ~= phys then c.CustomPhysicalProperties = phys end
        end
    end
end

local LimbOffsets = {
    Head = CFrame.new(0, 1.5, 0), ["Left Arm"] = CFrame.new(-1.5, 0, 0), ["Right Arm"] = CFrame.new(1.5, 0, 0),
    ["Left Leg"] = CFrame.new(-0.5, -2, 0), ["Right Leg"] = CFrame.new(0.5, -2, 0), Torso = CFrame.new(),
}
local function RepositionLimbs(char, resetVel)
    local hrp, torso = char:FindFirstChild("HumanoidRootPart"), char:FindFirstChild("Torso")
    if not hrp or not torso then return end
    local neck = torso:FindFirstChild("Neck")
    if neck and neck.Enabled then return end
    local look = hrp.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    if flat.Magnitude < 0.001 then return end
    local cf = CFrame.lookAt(hrp.Position, hrp.Position + flat.Unit)
    for name, off in pairs(LimbOffsets) do
        local p = char:FindFirstChild(name)
        if p and p:IsA("BasePart") then p.CFrame = cf * off if resetVel then ResetVelocity(p) end end
    end
end

local function IsPartOwner(part)
    if not (part and part:IsA("BasePart")) then return false end
    local parent = part.Parent
    local head = part.Name == "HumanoidRootPart" and parent and parent:FindFirstChild("Head")
    local po = head and head:FindFirstChild("PartOwner")
    if po and po.Value == localPlayer.Name then return true end
    po = part:FindFirstChild("PartOwner")
    if po then return po.Value == localPlayer.Name end
    po = parent and parent:FindFirstChild("PartOwner", true)
    return po ~= nil and po.Value == localPlayer.Name
end
local function IsNetworkOwner(part)
    if not (part and part:IsA("BasePart")) then return false end
    local r = part.AssemblyRootPart or part
    return not r.Anchored and r.ReceiveAge == 0
end

local function Grab(part, cf)
    local _, root, hum = Char()
    if not (root and hum and hum.Health > 0 and part and part.Parent and part:IsA("BasePart")) then return end
    local n = (cf or root.CFrame) * CFrame.new(0, 1.593, 0)
    if R.SetNetworkOwner then R.SetNetworkOwner:FireServer(part, CFrame.new(n.Position, part.CFrame.Position)) end
end

local Owning = false
local function SNO(part, timeout)
    local char, root, hum = Char()
    local head = char and char:FindFirstChild("Head")
    if not (head and root and hum and hum.Health > 0) then return false end
    if not part or not part:IsA("BasePart") or not part.Parent then return false end
    if IsPartOwner(part) then return true end
    if Owning then return false end
    Owning = true
    local far = (root.Position - part.Position).Magnitude >= 31
    local rootCF, headCF, tpCF = root.CFrame, head.CFrame, root.CFrame
    local hb
    if far then
        RunService:BindToRenderStep("K4Client", Enum.RenderPriority.Camera.Value - 1, function() root.CFrame = rootCF head.CFrame = headCF end)
        hb = RunService.Heartbeat:Connect(function() rootCF = root.CFrame headCF = head.CFrame root.CFrame = tpCF head.CFrame = tpCF end)
    end
    pcall(function()
        local t0, limit = tick(), timeout or 0.65
        while not unloaded and part.Parent and not IsPartOwner(part) and hum.Health > 0 and root.Parent and tick() - t0 < limit do
            if far then tpCF = CFrame.new(part.Position - Vector3.new(0, 22, 0)) end
            RunService.Heartbeat:Wait()
            Grab(part, far and tpCF or nil)
        end
    end)
    if far then
        pcall(function() RunService:UnbindFromRenderStep("K4Client") end)
        if hb then hb:Disconnect() end
        head.CFrame = headCF root.CFrame = rootCF
    end
    Owning = false
    return IsPartOwner(part)
end

local function FindNicePart(model)
    if not (model and model:IsA("Model")) then return end
    local fallback
    for _, p in ipairs(model:GetDescendants()) do
        if p:IsA("BasePart") and p.CanQuery and not p.Anchored and p.Name ~= "Button" then
            fallback = fallback or p
            if (p.AssemblyRootPart or p) == p then return p end
        end
    end
    return fallback
end

local Spawning = false
local function SpawnToy(name, cf)
    local _, root = Char()
    local folder = MyInventory()
    if not (root and folder and R.SpawnToy) then return end
    local can = localPlayer:FindFirstChild("CanSpawnToy")
    if can and can.Value == false then repeat task.wait() until can.Value or unloaded end
    while Spawning and not unloaded do task.wait() end
    Spawning = true
    local pos = CFrame.new((cf or (root.CFrame + Vector3.new(0, 15, 0))).Position) + Vector3.new(0, 0, 20)
    local rp = workspace:FindFirstChild("RotateOrientPart")
    local rot = rp and rp.Rotation or Vector3.zero
    local found
    local conn = folder.ChildAdded:Connect(function(c) if c.Name == name then found = c end end)
    task.spawn(function() pcall(function() R.SpawnToy:InvokeServer(name, pos, rot) end) end)
    local t = tick()
    while not found and tick() - t < 1.3 do RunService.Heartbeat:Wait() end
    conn:Disconnect() Spawning = false
    return found
end
local function DestroyToy(toy) if toy and toy:IsA("Model") and R.DestroyToy then R.DestroyToy:FireServer(toy) end end

local function SetFlag(t, on, interval, fn)
    t.Enabled = on and not unloaded
    t.Token = (t.Token or 0) + 1
    local token = t.Token
    if not t.Enabled then return end
    task.spawn(function()
        while t.Enabled and t.Token == token and not unloaded do pcall(fn) task.wait(interval) end
    end)
end

--// CLICK TELEPORT ---------------------------------------------------
local ClickTP = { Smooth = true, Ctrl = false, N = 0 }
local function AimRay()
    local cam = workspace.CurrentCamera
    local params = RaycastParams.new() params.FilterType = Enum.RaycastFilterType.Exclude
    local c = Char()
    if c then params.FilterDescendantsInstances = { c } end
    local ray
    if UIS.TouchEnabled and not UIS.MouseEnabled then
        local vs = cam.ViewportSize ray = cam:ViewportPointToRay(vs.X / 2, vs.Y / 2)
    else
        local loc = UIS:GetMouseLocation() ray = cam:ViewportPointToRay(loc.X, loc.Y)
    end
    return workspace:Raycast(ray.Origin, ray.Direction * 2000, params)
end
local function DoClickTP()
    local hit = AimRay()
    local _, root = Char()
    if not (hit and root) then return end
    ClickTP.N += 1
    local id = ClickTP.N
    local part = root.AssemblyRootPart or root
    local startPos = part.Position
    local goal = hit.Position + Vector3.new(0, 3, 0)
    local rot = part.CFrame - part.Position
    if not ClickTP.Smooth then TP(part, CFrame.new(goal) * rot) return end
    local t0 = tick()
    while id == ClickTP.N and not unloaded and part.Parent do
        local a = math.min((tick() - t0) / 0.3, 1)
        local e = a * (2 - a)
        TP(part, CFrame.new(startPos:Lerp(goal, e)) * rot)
        if e >= 1 then break end
        task.wait()
    end
end
local function playerUnderMouse()
    local cam = workspace.CurrentCamera
    if not cam then return end
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    local c = Char()
    if c then params.FilterDescendantsInstances = { c } end
    local hit = workspace:Raycast(cam.CFrame.Position, cam.CFrame.LookVector * 1000, params)
    local inst = hit and hit.Instance
    return inst and inst.Parent and Players:GetPlayerFromCharacter(inst.Parent)
end
track(UIS.InputBegan:Connect(function(i, gp)
    if gp or unloaded then return end
    if i.UserInputType == Enum.UserInputType.MouseButton1 and ClickTP.Ctrl and UIS:IsKeyDown(Enum.KeyCode.LeftControl) then DoClickTP() end
end))

--// ANTI LAG ---------------------------------------------------------
local AL = { Enabled = false, Auto = true, Sens = 3, Welds = setmetatable({}, { __mode = "k" }) }
local function weldValid(w)
    local function ok(p)
        if not (p and p:IsA("BasePart")) then return false end
        local pos = p.Position
        return math.abs(math.abs(pos.X) - 2147483648) > 1e9 and math.abs(math.abs(pos.Z) - 2147483648) > 1e9
    end
    return ok(w.Part0) and ok(w.Part1)
end
local function unhookWeld(w, restore)
    local rec = AL.Welds[w] if not rec then return end
    for _, c in ipairs(rec.Conns) do c:Disconnect() end
    AL.Welds[w] = nil
    if restore and not w.Parent and rec.Parent and rec.Parent.Parent then w.Parent = rec.Parent end
end
local function hookWeld(w)
    if not AL.Enabled or not w:IsA("WeldConstraint") or w.Name ~= "StickyWeld" or AL.Welds[w] then return end
    local rec = { Parent = w.Parent, Conns = {} } AL.Welds[w] = rec
    local function check()
        if w.Part0 and w.Part1 and not weldValid(w) then
            if w.Parent then rec.Parent = w.Parent w.Parent = nil end
        elseif not w.Parent and rec.Parent and rec.Parent.Parent then w.Parent = rec.Parent end
    end
    rec.Conns = {
        w:GetPropertyChangedSignal("Enabled"):Connect(check),
        w:GetPropertyChangedSignal("Part0"):Connect(check),
        w:GetPropertyChangedSignal("Part1"):Connect(check),
        w.Destroying:Connect(function() unhookWeld(w, false) end),
    }
    check()
end
local alConn
local function SetAntiLag(on)
    on = on and not unloaded AL.Enabled = on
    local ps = localPlayer:FindFirstChild("PlayerScripts")
    for _, n in ipairs({ "CharacterAndBeamMove", "StickyPartsTouchDetection" }) do
        local s = ps and ps:FindFirstChild(n) if s then s.Enabled = not on end
    end
    if alConn then alConn:Disconnect() alConn = nil end
    if on then
        alConn = workspace.DescendantAdded:Connect(hookWeld)
        for _, d in ipairs(workspace:GetDescendants()) do if d.Name == "StickyWeld" then hookWeld(d) end end
        task.delay(1.5, function()
            if unloaded or not AL.Enabled then return end
            for _, p in ipairs(Players:GetPlayers()) do
                local c = p.Character
                if c then for _, ch in ipairs(c:GetChildren()) do if ch.Name == "GrabParts" then ch:Destroy() end end end
            end
        end)
    else
        for w in pairs(table.clone(AL.Welds)) do unhookWeld(w, true) end
    end
end
local alReady = false
task.delay(2.5, function() alReady = true end)
track(RunService.Heartbeat:Connect(function(dt)
    if unloaded or not alReady or not AL.Auto or AL.Enabled then return end
    if math.floor(1 / dt) < AL.Sens then
        Notify("Anti Lag ativado (FPS baixo)")
        if UIRef.AntiLag then UIRef.AntiLag:Set(true) else SetAntiLag(true) end
    end
end))

--// ANTI KICK --------------------------------------------------------
local AK = { Enabled = false, Transparency = 0.9, Shuriken = nil }
local function SetAntiKick(on)
    on = on and not unloaded AK.Enabled = on AK.Token = (AK.Token or 0) + 1 local my = AK.Token
    if not on then if AK.Shuriken then DestroyToy(AK.Shuriken) AK.Shuriken = nil end return end
    task.spawn(function()
        while AK.Enabled and AK.Token == my and not unloaded do
            task.wait(0.03)
            local char, root, hum = Char()
            local hitbox = root and root:FindFirstChild("RagdollTouchedHitbox")
            if char and hum and hitbox and hum.Health > 0 then
                if inPlot and inPlot.Value then
                    repeat task.wait() until not inPlot.Value or inOwnedPlot.Value or not AK.Enabled or unloaded
                end
                local s = AK.Shuriken
                local sp0 = s and s:FindFirstChild("StickyPart")
                local weld = sp0 and sp0:FindFirstChild("StickyWeld")
                if not (s and s.Parent and weld and weld.Part1 == hitbox) then
                    if s then DestroyToy(s) AK.Shuriken = nil end
                    local ns = SpawnToy("NinjaShuriken", root.CFrame + Vector3.new(0, 15, 0))
                    local sp = ns and ns:WaitForChild("StickyPart", 1.5)
                    local sw = sp and sp:WaitForChild("StickyWeld", 1.5)
                    if sp and sw and SNO(sp) then
                        ns.Name = "ShurikenK4"
                        task.spawn(function() local ti = sp:WaitForChild("TouchInterest", 2.5) if ti then ti:Destroy() end end)
                        if R.StickyPartEvent then
                            R.StickyPartEvent:FireServer(sp, hitbox, CFrame.new(0, -0.3, 0) * CFrame.Angles(math.pi / 2, 0, 0))
                        end
                        local t0 = tick()
                        repeat RunService.Heartbeat:Wait()
                        until sw.Part1 == hitbox or not sw.Parent or not hitbox.Parent or hum.Health == 0 or tick() - t0 > 0.5
                        AK.Shuriken = ns
                    else DestroyToy(ns) end
                end
                local sh = AK.Shuriken
                if sh and sh.Parent then
                    for _, c in ipairs(sh:GetChildren()) do
                        if c:IsA("BasePart") then
                            if (c:IsA("MeshPart") or c.Name == "Part") and c.Transparency ~= AK.Transparency then c.Transparency = AK.Transparency end
                            c.CanCollide = false c.CanQuery = false
                        end
                    end
                end
            end
        end
    end)
end

local AK2 = { Enabled = false }
local function SetAntiKick2(on)
    AK2.Enabled = on and not unloaded AK2.Token = (AK2.Token or 0) + 1 local my = AK2.Token
    if not AK2.Enabled then return end
    task.spawn(function()
        while AK2.Enabled and AK2.Token == my and not unloaded do
            task.wait(0.2)
            local _, _, hum = Char()
            if hum and (not hum:GetAttribute("BrokenPCLD") or hum.Health <= 0) then
                local done
                if hum.Health > 0 then
                    Notify("Quebrando PCLD...")
                    task.spawn(function() repeat hum.Health = 0 hum:ChangeState(Enum.HumanoidStateType.Dead) task.wait() until done end)
                end
                local c1 = localPlayer.CharacterAdded:Wait() done = true
                local h2 = c1:WaitForChild("Humanoid", 5)
                if h2 then
                    local done2
                    task.spawn(function() repeat h2.Health = 0 h2:ChangeState(Enum.HumanoidStateType.Dead) task.wait() until done2 end)
                    local c2 = localPlayer.CharacterAdded:Wait() done2 = true
                    local h3 = c2:WaitForChild("Humanoid", 5)
                    if h3 then h3:SetAttribute("BrokenPCLD", true) Notify("PCLD quebrado!") end
                end
            end
        end
    end)
end

local KickFlags = { Auto = true, Leave = true, N = 0, Last = 0 }
do
    local gce = ReplicatedStorage:FindFirstChild("GameCorrectionEvents")
    local gcn = gce and gce:FindFirstChild("GameCorrectionsNotify")
    if gcn then
        track(gcn.OnClientEvent:Connect(function(arg)
            if arg ~= "Flying" or unloaded then return end
            local now = tick()
            if now - KickFlags.Last > 1 then KickFlags.N = 1 else KickFlags.N += 1 end
            KickFlags.Last = now
            if KickFlags.Auto then
                if KickFlags.N >= 4 and KickFlags.Leave then return localPlayer:Kick("K4HUB Lite (Auto Reset)\nKick evitado") end
                local _, _, h = Char()
                if h then
                    h:ChangeState(Enum.HumanoidStateType.Running) h:ChangeState(Enum.HumanoidStateType.Dead)
                    if KickFlags.N == 1 then Notify("Reset por kick flag") end
                end
            end
        end))
    end
end

--// ANTI GRAB ---------------------------------------------------------
local AG = { Enabled = false, Type = "Normal", Active = false }
local function AntiGrabRun()
    if unloaded or not AG.Enabled or AG.Active or not (isHeld and isHeld.Value) then return end
    SafeFire(R.Struggle)
    local char, root, hum = Char()
    local torso = char and char:FindFirstChild("Torso")
    local neck = torso and torso:FindFirstChild("Neck")
    if not (hum and torso) then return end
    hum.RequiresNeck = false hum.AutoRotate = false ResetVelocity(root or torso)
    local pos = torso.Position
    local look = torso.CFrame.LookVector
    local dir = Vector3.new(look.X, 0, look.Z).Unit
    AG.Active = true
    local sit = AG.Type == "Anti-Kill"
    local noRag = AG.Type == "No Ragdoll"
    local nextS, nextR = tick() + 1 / 30, 0
    local cam = workspace.CurrentCamera
    local conn
    conn = RunService.RenderStepped:Connect(function(dt)
        local now = tick()
        if now >= nextS then SafeFire(R.Struggle) nextS = now + 1 / 30 end
        if root and not noRag and now >= nextR then SafeFire(R.RagdollRemote, root, sit and 0.11 or 0) nextR = now + 1 / 30 end
        local move = hum.MoveDirection
        if move.Magnitude > 0 then pos += move * 16 * dt end
        if (cam.CFrame.Position - cam.Focus.Position).Magnitude < 1 then move = cam.CFrame.LookVector end
        local flat = Vector3.new(move.X, 0, move.Z)
        if flat.Magnitude > 0 then dir = dir:Lerp(flat.Unit, math.min(dt * 12, 1)).Unit end
        ResetVelocity(root or torso)
        torso.CFrame = CFrame.lookAt(pos, pos + dir)
        hum.Sit = sit
        if not neck or not neck.Enabled then ToggleCollisions(char, false) RepositionLimbs(char, true) end
        for _, tr in ipairs(hum:GetPlayingAnimationTracks()) do
            if tr.Animation and tr.Animation.AnimationId == "rbxassetid://7047322890" then tr:Stop() end
        end
        local scream = root and root:FindFirstChild("Scream")
        if scream then scream.Playing = false end
        if not isHeld.Value or not AG.Enabled or not hum.Parent or hum.Health <= 0 or unloaded then
            AG.Active = false
            if sit then task.delay(0.1, function() if hum.Parent and not hum.SeatPart then hum.Sit = false hum:ChangeState(Enum.HumanoidStateType.Running) end end) end
            if hum.Parent then hum.AutoRotate = true end
            conn:Disconnect()
        end
    end)
end
if isHeld then track(isHeld:GetPropertyChangedSignal("Value"):Connect(AntiGrabRun)) end
local function SetAntiGrab(on) AG.Enabled = on and not unloaded AntiGrabRun() end

--// GUCCI ANTI GRAB ----------------------------------------------------
local GU = { Enabled = false, Type = "CreatureBlobman", S = nil, Running = false }
local function jiggle(hum)
    if not hum.Parent or hum.Health <= 0 then return end
    hum.Sit = true task.wait(0.05)
    if hum.Parent then hum.Sit = false end
    task.wait(0.05)
end
local function hideVehicle(d)
    if d:IsA("BasePart") then d.Transparency = 1 d.CanCollide = false
    elseif d:IsA("Decal") or d:IsA("Texture") then d.Transparency = 1
    elseif d.Name == "ItemSpawnSound" then d:Destroy() end
end
local function GucciSoft(S)
    for _, c in ipairs(S.Conns) do c:Disconnect() end
    table.clear(S.Conns)
    if S.BP then S.BP:Destroy() S.BP = nil end
    if S.Ragdoll and S.HRP and S.HRP.Parent then SafeFire(R.RagdollRemote, S.HRP, 0.15) end
    S.Ragdoll = nil
    local hum = S.Hum
    if hum and hum.Parent then
        hum:SetStateEnabled(Enum.HumanoidStateType.Jumping, S.Jumping)
        if hum.SeatPart == S.Seat or not hum.SeatPart then hum.Sit = false end
    end
end
local function GucciFull()
    local S = GU.S if not S then return end
    GU.S = nil GucciSoft(S)
    if S.HideConn then S.HideConn:Disconnect() end
    if S.Type == "Train" then
        if S.Seat and S.Seat.Parent then S.Seat.Transparency = S.T S.Seat.CanCollide = S.C end
    else DestroyToy(S.Obj) end
end
local function GucciGetVehicle(gtype)
    if gtype == "Train" then
        local map = workspace:FindFirstChild("Map")
        local tw = map and map:FindFirstChild("AlwaysHereTweenedObjects")
        local tr = tw and tw:FindFirstChild("Train")
        local obj = tr and tr:FindFirstChild("Object") and tr.Object:FindFirstChild("ObjectModel")
        return obj, obj and obj:FindFirstChildWhichIsA("Seat"), nil
    end
    local obj = SpawnToy(gtype, CFrame.new(100000, 500000, 0))
    local seat = obj and obj:WaitForChild("VehicleSeat", 1.25)
    if not seat then return obj end
    return obj, seat, FindNicePart(obj)
end
local function GucciLoop()
    local character = localPlayer.Character
    local grace = 0
    while GU.Enabled and not unloaded do
        task.wait()
        local char, root, hum = Char()
        if char ~= character then character = char grace = os.clock() + 1 end
        local S = GU.S
        if S and (S.Type ~= GU.Type or not S.Obj.Parent or not S.Seat.Parent or S.Char ~= char) then GucciFull() S = nil end
        local ragdolled = hum and hum:FindFirstChild("Ragdolled")
        if not (root and hum and hum.Health > 0 and ragdolled) or isHeld.Value or ragdolled.Value then continue end
        if not S then
            local gtype = GU.Type
            local obj, seat, vroot = GucciGetVehicle(gtype)
            if not seat then
                if obj and gtype ~= "Train" then DestroyToy(obj) end
                if gtype == "Train" and not GU.Warned then GU.Warned = true Notify("Trem não existe ou não tem assento!") end
                continue
            end
            if not (GU.Enabled and GU.Type == gtype and localPlayer.Character == char and obj.Parent and seat.Parent) then
                if gtype ~= "Train" then DestroyToy(obj) end continue
            end
            S = { Obj = obj, Seat = seat, Root = vroot, Char = char, Hum = hum, HRP = root, Type = gtype, Conns = {},
                  T = seat.Transparency, C = seat.CanCollide, Jumping = hum:GetStateEnabled(Enum.HumanoidStateType.Jumping) }
            GU.S = S
            if gtype ~= "Train" then
                for _, d in ipairs(obj:GetDescendants()) do hideVehicle(d) end
                S.HideConn = obj.DescendantAdded:Connect(hideVehicle)
            end
        end
        local gtype, obj, seat, vroot = S.Type, S.Obj, S.Seat, S.Root
        local function valid()
            return GU.Enabled and GU.Type == gtype and localPlayer.Character == char and obj.Parent and seat.Parent
                and root.Parent and hum.Parent and hum.Health > 0 and not isHeld.Value and not ragdolled.Value
                and not (seat.Occupant and seat.Occupant ~= hum)
        end
        if seat.Occupant and seat.Occupant ~= hum then GucciFull() continue end
        local welded = false
        seat.Transparency = 1 seat.CanCollide = false hum.Sit = false
        table.insert(S.Conns, seat.ChildAdded:Connect(function(c) if GU.S == S and c.Name == "SeatWeld" then c.Enabled = false c:Destroy() welded = true end end))
        table.insert(S.Conns, char.ChildAdded:Connect(function(c) if GU.S == S and c:IsA("LocalScript") and c.Name:lower():find("control") then c.Enabled = false c:Destroy() end end))
        local t0, cf0 = os.clock(), root.CFrame
        local stopAt
        S.Ragdoll = true
        local rc
        rc = RunService.Heartbeat:Connect(function()
            if not valid() then rc:Disconnect()
            elseif stopAt and os.clock() >= stopAt then S.Ragdoll = false SafeFire(R.RagdollRemote, root, 0.15) rc:Disconnect()
            else SafeFire(R.RagdollRemote, root, 0) end
        end)
        table.insert(S.Conns, rc)
        SafeFire(R.RagdollRemote, root, 0) task.wait()
        if not valid() then if GU.S == S then GucciSoft(S) end jiggle(hum) continue end
        seat:Sit(hum)
        repeat task.wait() until not valid() or welded or os.clock() - t0 > 0.75
        if not valid() or not welded then
            local sitting = hum.Sit and seat.Occupant == hum
            if GU.S == S then GucciFull() end
            if not sitting then jiggle(hum) end continue
        end
        hum.Sit = false
        local now = os.clock() stopAt = now + 0.15
        if now < grace then TP(root, cf0) end
        if gtype ~= "Train" and vroot and vroot.Parent and (IsNetworkOwner(vroot) or SNO(vroot)) then
            if not valid() then GucciFull() jiggle(hum) continue end
            local bp = Instance.new("BodyPosition")
            bp.Name = "GucciBP" bp.D = 200 bp.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bp.Position = Vector3.new(math.random(-100000, 100000), 100000, math.random(-100000, 100000))
            S.BP = bp obj.Name = "GucciK4" bp.Parent = vroot
        end
        hum:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
        while valid() do task.wait() end
        local sp = hum.Parent and hum.Health > 0 and hum.SeatPart
        if sp and sp ~= seat then Notify("Você não pode sentar em outros veículos no Gucci!") end
        local occ = seat.Occupant
        local other = occ and occ ~= hum and Players:GetPlayerFromCharacter(occ.Parent)
        if other then Notify(other.DisplayName .. " sentou no seu gucci!") end
        if GU.S == S then GucciSoft(S) if other then GucciFull() end end
        jiggle(hum)
    end
end
local function SetGucci(on)
    GU.Enabled = on and not unloaded
    if not GU.Enabled then GucciFull() return end
    if GU.Running then return end
    GU.Running = true
    task.spawn(function()
        local ok, err = pcall(GucciLoop) GucciFull() GU.Running = false
        if not ok then warn("[Gucci] " .. tostring(err)) if UIRef.Gucci then UIRef.Gucci:Set(false) end end
    end)
end

--// OUTRAS DEFESAS -----------------------------------------------------
local AE = { Enabled = false }
track(workspace.ChildAdded:Connect(function(child)
    if unloaded or not AE.Enabled or child.Name ~= "Part" or not child:IsA("BasePart") then return end
    local char, root, hum = Char()
    if not (char and root and hum) then return end
    if (child.Position - root.Position).Magnitude <= 20 then
        root.Anchored = true task.wait(0.02)
        if not hum.SeatPart then hum.Sit = false end
        for _, d in ipairs(char:GetDescendants()) do if d.Name == "RagdollLimbPart" and d:IsA("BasePart") then d.CanCollide = false end end
        ResetVelocity(root) root.Anchored = false
    end
end))

local ABurn = { Enabled = false }
task.spawn(function()
    local map = workspace:WaitForChild("Map", 15)
    local hole = map and map:FindFirstChild("Hole")
    local small = hole and hole:FindFirstChild("PoisonSmallHole")
    local ext = small and small:FindFirstChild("ExtinguishPart")
    if not ext then return end
    local tex = ext:FindFirstChild("Tex") if tex then tex:Destroy() end
    ext.Transparency = 1
    local function onChar(character)
        local hrp = character:WaitForChild("HumanoidRootPart", 2)
        if not hrp or unloaded then return end
        track(hrp.ChildAdded:Connect(function(child)
            if unloaded or child.Name ~= "FireParticleEmitter" or not ABurn.Enabled then return end
            local orig = ext.CFrame
            local light = hrp:FindFirstChild("FireLight") if light then light:Destroy() end
            child.Enabled = false
            local pg = localPlayer:FindFirstChild("PlayerGui")
            local ov = pg and pg:FindFirstChild("ScreenOverlayGui")
            local ff = ov and ov:FindFirstChild("FireFade") if ff then ff.Visible = false end
            while child.Parent and hrp.Parent and not unloaded do ext.CFrame = hrp.CFrame task.wait() end
            ext.CFrame = orig
        end))
    end
    track(localPlayer.CharacterAdded:Connect(onChar))
    local c = Char() if c then onChar(c) end
end)

local AV = { Enabled = false }
local function SetAntiVoid(on)
    SetFlag(AV, on, 0.03, function()
        local _, root = Char()
        if root and (root.Position.Y >= 10000 or root.Position.Y <= -500) then TP(root, CFrame.new(0, 15, 0)) end
    end)
end
local origFallen = workspace.FallenPartsDestroyHeight
local function SetDisableVoid(on) workspace.FallenPartsDestroyHeight = on and (0 / 0) or origFallen end

local ASt = { Enabled = false }
local function SetAntiSticky(on)
    SetFlag(ASt, on, 0.1, function()
        local char = Char() if not char then return end
        local inv = MyInventory()
        local items = workspace:FindFirstChild("PlotItems")
        for _, bp in ipairs(char:GetDescendants()) do
            if bp:IsA("BasePart") then
                for _, p in ipairs(bp:GetConnectedParts()) do
                    if p.Name == "StickyPart"
                        and not (inv and p:IsDescendantOf(inv))
                        and not (items and p:IsDescendantOf(items) and not inOwnedPlot.Value) then
                        for _, ch in ipairs(p:GetChildren()) do if ch:IsA("TouchInterest") then ch:Destroy() end end
                        local np = p.Parent and FindNicePart(p.Parent)
                        if np then Grab(np) end
                    end
                end
            end
        end
    end)
end

local ASn = { Enabled = false }
local function SetAntiSnowball(on)
    SetFlag(ASn, on, 0.03, function()
        if GU.Enabled then return end
        local char, root, hum = Char()
        local weld = root and root:FindFirstChild("WeldHRP")
        if weld and hum and hum.Health > 0 then
            SafeFire(R.RagdollRemote, root, 0.5)
            if not hum.SeatPart then hum.Sit = false end
            hum.AutoRotate = true
            if weld.Enabled then
                ContextActionService:UnbindAction("JumpRemover")
                hum:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
                RepositionLimbs(char) ToggleCollisions(char, false, false, true)
            end
        end
    end)
    if not on then local c = Char() if c then ToggleCollisions(c, true) end end
end

local APt = { Enabled = false, Conns = {} }
local function paintPart(d)
    if d:IsA("BasePart") and d.Name == "PaintPlayerPart" then
        d.CanTouch = not APt.Enabled
        if APt.Enabled and not APt.Conns[d] then
            APt.Conns[d] = d:GetPropertyChangedSignal("CanTouch"):Connect(function() if APt.Enabled then d.CanTouch = false end end)
        end
    end
end
local aptConn
local function SetAntiPaint(on)
    APt.Enabled = on and not unloaded
    if aptConn then aptConn:Disconnect() aptConn = nil end
    for _, d in ipairs(workspace:GetDescendants()) do paintPart(d) end
    if APt.Enabled then aptConn = workspace.DescendantAdded:Connect(paintPart)
    else for _, c in pairs(APt.Conns) do c:Disconnect() end table.clear(APt.Conns) end
end

local function SetAntiPoison(on)
    local map = workspace:FindFirstChild("Map")
    local hole = map and map:FindFirstChild("Hole")
    for _, n in ipairs({ "PoisonBigHole", "PoisonSmallHole" }) do
        local h = hole and hole:FindFirstChild(n)
        if h then
            for _, pn in ipairs({ "PoisonHurtPart", "PaintPlayerPart" }) do
                local p = h:FindFirstChild(pn) if p then p.CanTouch = not on end
            end
        end
    end
end

local AB2 = { Enabled = false }
local function abRestore()
    local _, root = Char()
    if AB2.Att then
        if AB2.Att.Parent and root and AB2.Char == root.Parent then AB2.Att.Parent = root
        elseif AB2.Att.Parent then AB2.Att:Destroy() end
        AB2.Att = nil
    end
    if AB2.Bool then if AB2.Bool.Parent then AB2.Bool:Destroy() end AB2.Bool = nil end
end
local function SetAntiBlobman(on)
    AB2.Enabled = on and not unloaded AB2.Token = (AB2.Token or 0) + 1 local my = AB2.Token
    if not AB2.Enabled then abRestore() return end
    task.spawn(function()
        while AB2.Enabled and AB2.Token == my and not unloaded do
            task.wait()
            local char, root = Char()
            if root then
                if AB2.Char ~= char then
                    if AB2.Att then AB2.Att:Destroy() AB2.Att = nil end
                    if AB2.Bool then AB2.Bool:Destroy() AB2.Bool = nil end
                    AB2.Char = char
                end
                local att = not AB2.Att and root:FindFirstChild("RootAttachment")
                if att and att:IsA("Attachment") then
                    task.wait(0.5) AB2.Att = att att.Parent = ReplicatedStorage
                    AB2.Bool = Instance.new("BoolValue", root) AB2.Bool.Name = "RootAttachment"
                end
                if root.Massless then root.Massless = false end
            end
        end
    end)
end

local LT, LTcf = { Enabled = false }, nil
local function SetLoopTP(on)
    if on then local _, r = Char() LTcf = r and r.CFrame end
    SetFlag(LT, on, 0.04, function()
        local c = Char()
        if c then c:PivotTo(CFrame.new(math.random(-1000, 1000), -7.35, math.random(-1000, 1000))) end
    end)
    if not on and LTcf then local c = Char() if c then c:PivotTo(LTcf) end LTcf = nil end
end

--// AUTO CLUTCH --------------------------------------------------------
local AC = { Enabled = false, Threshold = -60, FreezeTime = 1, Cooldown = 3, GroundCheck = true, Active = false, LastTrigger = -999 }

local function FreezeInPlace(root, duration)
    local cf = root.CFrame
    local conn
    conn = RunService.Heartbeat:Connect(function()
        if unloaded or not root.Parent then
            if conn.Connected then conn:Disconnect() end
            return
        end
        root.CFrame = cf
        root.AssemblyLinearVelocity = Vector3.zero
        root.AssemblyAngularVelocity = Vector3.zero
    end)
    task.wait(duration)
    if conn.Connected then conn:Disconnect() end
end

local function DoAutoClutch()
    if AC.Active or unloaded then return end
    local char, root, hum = Char()
    if not (char and root and hum) or hum.Health <= 0 then return end
    AC.Active = true
    AC.LastTrigger = os.clock()

    FreezeInPlace(root, AC.FreezeTime)
    if unloaded or not root.Parent then AC.Active = false return end

    local pallet = SpawnToy("PalletLightBrown", root.CFrame * CFrame.new(0, -3, -1))
    if pallet then
        local part = FindNicePart(pallet) or pallet.PrimaryPart
        if part and SNO(part, 1) then
            local targetCF = CFrame.new(root.Position - Vector3.new(0, 4.5, 0))
            pcall(function() pallet:PivotTo(targetCF) end)
            ResetVelocity(part)
            task.delay(0.3, function() if part.Parent then ResetVelocity(part) end end)
        else
            DestroyToy(pallet)
        end
    end

    Notify("Auto Clutch: pallet spawnado!")
    AC.Active = false
end

local acFallTimer = 0
track(RunService.Heartbeat:Connect(function(dt)
    if unloaded or not AC.Enabled or AC.Active then acFallTimer = 0 return end
    local char, root, hum = Char()
    if not (root and hum) or hum.Health <= 0 then acFallTimer = 0 return end
    local grounded = AC.GroundCheck and hum.FloorMaterial ~= Enum.Material.Air
    local vy = root.AssemblyLinearVelocity.Y
    if not grounded and vy <= AC.Threshold then
        acFallTimer += dt
    else
        acFallTimer = 0
    end
    if acFallTimer >= 0.3 and (os.clock() - AC.LastTrigger) >= AC.Cooldown then
        acFallTimer = 0
        task.spawn(DoAutoClutch)
    end
end))

local function SetAutoClutch(on) AC.Enabled = on and not unloaded end

local function UnloadDefense()
    pcall(SetAntiKick, false) pcall(SetAntiKick2, false) pcall(SetAntiLag, false)
    pcall(SetAntiGrab, false) pcall(SetGucci, false) pcall(SetAntiBlobman, false)
    pcall(SetAntiVoid, false) pcall(SetAntiSticky, false) pcall(SetAntiSnowball, false)
    pcall(SetAntiPaint, false) pcall(SetAntiPoison, false) pcall(SetDisableVoid, false)
    pcall(SetLoopTP, false) pcall(SetAutoClutch, false)
    AE.Enabled, ABurn.Enabled = false, false
    pcall(function() RunService:UnbindFromRenderStep("K4Client") end)
end

--====================================================================
-- TOYS AURA (objetos em formas geométricas)
--====================================================================
local TA = {
    Enabled = false, Shape = "Circle", GrabType = "Aura",
    LimitEnabled = false, Limit = 100, OwnOnly = false,
    FaceCenter = true, Collisions = false, Responsiveness = 55, Distance = 31,
    AutoMove = false, MoveSpeed = 5, AutoRotate = false, RotSpeed = 1.5,
    Bob = false, BobHeight = 3, BobSpeed = 2,
    Radius = 20, Height = 20, Spacing = 1, Rows = 5, Turns = 3,
    PosType = "You", CustomPos = CFrame.new(0, 50, 0),
    Off = Vector3.new(0, 10, 0), Rot = Vector3.zero,
    Models = {}, Set = {}, Movers = {}, Roots = setmetatable({}, { __mode = "k" }),
    ShapePhase = 0, MovePhase = 0, BobPhase = 0, Updating = false,
}
local TAShapes, TAShapeNames, TACache = {}, {}, {}
local function AddShape(name, gen, closed)
    if not TAShapes[name] then table.insert(TAShapeNames, name) end
    TAShapes[name] = { Gen = gen, Closed = closed }
    table.clear(TACache)
end
local function GetPath(pts, count, closed)
    local out, segs, total = {}, {}, 0
    local n = closed and #pts or #pts - 1
    for i = 1, n do local m = (pts[i % #pts + 1] - pts[i]).Magnitude segs[i] = m total += m end
    if total == 0 then return table.create(count, pts[1] or Vector3.zero) end
    for i = 1, count do
        local d = (i - 1) / (closed and count or math.max(count - 1, 1)) * total
        local k = 1
        while k < n and d > segs[k] do d -= segs[k] k += 1 end
        local a = segs[k] > 0 and math.clamp(d / segs[k], 0, 1) or 0
        out[i] = pts[k]:Lerp(pts[k % #pts + 1], a)
    end
    return out
end
local TAU = math.pi * 2
local function Row(i, n, rows)
    local per = math.floor(n / rows)
    local extra = n % rows
    local lim = (per + 1) * extra
    if i <= lim then return math.floor((i - 1) / (per + 1)), (i - 1) % (per + 1), per + 1 end
    local k = i - lim - 1
    return extra + math.floor(k / per), k % per, per
end
AddShape("Line", function(i, n) return Vector3.new(n == 1 and 0 or -1 + 2 * (i - 1) / (n - 1), 0, 0) end)
AddShape("Circle", function(i, n) local a = (i - 1) / n * TAU return Vector3.new(math.cos(a), 0, math.sin(a)) end)
for _, s in ipairs({ { "Triangle", 3 }, { "Square", 4 }, { "Pentagon", 5 }, { "Hexagon", 6 }, { "Octagon", 8 } }) do
    local pts = {}
    for i = 1, s[2] do local a = (i - 1) / s[2] * TAU - math.pi / 2 pts[i] = Vector3.new(math.cos(a), 0, math.sin(a)) end
    AddShape(s[1], pts, true)
end
AddShape("Diamond", { Vector3.new(0, 0, -1), Vector3.new(1, 0, 0), Vector3.new(0, 0, 1), Vector3.new(-1, 0, 0) }, true)
do
    local pts = {}
    for i = 1, 10 do
        local r = i % 2 == 1 and 1 or 0.42
        local a = (i - 1) / 10 * TAU - math.pi / 2
        pts[i] = Vector3.new(math.cos(a) * r, 0, math.sin(a) * r)
    end
    AddShape("Star", pts, true)
end
AddShape("Heart", function(i, n)
    local t = (i - 1) / n * TAU
    return Vector3.new(16 * math.sin(t) ^ 3 / 17, 0, -(13 * math.cos(t) - 5 * math.cos(2 * t) - 2 * math.cos(3 * t) - math.cos(4 * t)) / 17)
end, true)
AddShape("Flower", function(i, n) local t = (i - 1) / n * TAU local r = 0.62 + math.cos(t * 6) * 0.32 return Vector3.new(math.cos(t) * r, 0, math.sin(t) * r) end, true)
AddShape("Clover", function(i, n) local t = (i - 1) / n * TAU local r = 0.35 + math.abs(math.sin(t * 2)) * 0.65 return Vector3.new(math.cos(t) * r, 0, math.sin(t) * r) end, true)
AddShape("Infinity", function(i, n) local t = (i - 1) / n * TAU return Vector3.new(math.sin(t), 0, math.sin(t) * math.cos(t)) end, true)
AddShape("Spiral", function(i, n) local u = (i - 1) / math.max(n - 1, 1) local a = u * TAU * TA.Turns return Vector3.new(math.cos(a) * u, 0, math.sin(a) * u) end, false)
AddShape("Wave", function(i, n) local u = (i - 1) / math.max(n - 1, 1) return Vector3.new(-1 + 2 * u, math.sin(u * TAU * TA.Turns) * 0.5, 0) end, false)
AddShape("Cross", {
    Vector3.new(0.24, 0, -1), Vector3.new(0.24, 0, -0.24), Vector3.new(1, 0, -0.24), Vector3.new(1, 0, 0.24),
    Vector3.new(0.24, 0, 0.24), Vector3.new(0.24, 0, 1), Vector3.new(-0.24, 0, 1), Vector3.new(-0.24, 0, 0.24),
    Vector3.new(-1, 0, 0.24), Vector3.new(-1, 0, -0.24), Vector3.new(-0.24, 0, -0.24), Vector3.new(-0.24, 0, -1),
}, true)
AddShape("Arrow", {
    Vector3.new(-1, 0, -0.25), Vector3.new(0.2, 0, -0.25), Vector3.new(0.2, 0, -0.65), Vector3.new(1, 0, 0),
    Vector3.new(0.2, 0, 0.65), Vector3.new(0.2, 0, 0.25), Vector3.new(-1, 0, 0.25),
}, true)
AddShape("Crown", function(i, n) local t = (i - 1) / n * TAU return Vector3.new(math.cos(t), 0.15 + (0.5 + 0.5 * math.cos(t * 5)) ^ 1.5 * 0.75, math.sin(t)) end, true)
AddShape("Sphere", function(i, n) local y = 1 - 2 * (i - 0.5) / n local r = math.sqrt(math.max(0, 1 - y * y)) local a = 2.3999632 * i return Vector3.new(math.cos(a) * r, y, math.sin(a) * r) end)
AddShape("Dome", function(i, n) local y = (i - 0.5) / n local r = math.sqrt(1 - y * y) local a = 2.3999632 * i return Vector3.new(math.cos(a) * r, y, math.sin(a) * r) end)
AddShape("Box", {
    Vector3.new(-1, -1, -1), Vector3.new(1, -1, -1), Vector3.new(1, -1, 1), Vector3.new(-1, -1, 1), Vector3.new(-1, -1, -1),
    Vector3.new(-1, 1, -1), Vector3.new(1, 1, -1), Vector3.new(1, -1, -1), Vector3.new(1, 1, -1), Vector3.one,
    Vector3.new(1, -1, 1), Vector3.one, Vector3.new(-1, 1, 1), Vector3.new(-1, -1, 1), Vector3.new(-1, 1, 1), Vector3.new(-1, 1, -1),
}, false)
AddShape("Pyramid", {
    Vector3.new(-1, -1, -1), Vector3.new(1, -1, -1), Vector3.new(1, -1, 1), Vector3.new(-1, -1, 1), Vector3.new(-1, -1, -1),
    Vector3.new(0, 1, 0), Vector3.new(1, -1, -1), Vector3.new(0, 1, 0), Vector3.new(1, -1, 1), Vector3.new(0, 1, 0), Vector3.new(-1, -1, 1),
}, false)
AddShape("Cone", function(i, n) local u = (i - 1) / math.max(n - 1, 1) local a = u * TAU * TA.Turns return Vector3.new(math.cos(a) * (1 - u), -1 + 2 * u, math.sin(a) * (1 - u)) end, false)
AddShape("Cylinder", function(i, n) local rr = math.min(TA.Rows, math.max(1, math.floor(n / 3))) local r, c, w = Row(i, n, rr) local y = rr == 1 and 0 or -1 + 2 * r / (rr - 1) local a = c / w * TAU return Vector3.new(math.cos(a), y, math.sin(a)) end)
AddShape("Helix", function(i, n) local u = (i - 1) / math.max(n - 1, 1) local a = u * TAU * TA.Turns return Vector3.new(math.cos(a), -1 + 2 * u, math.sin(a)) end)
AddShape("Double Helix", function(i, n)
    local half = math.ceil(n / 2) local second = i > half
    if second then i -= half half = n - half end
    local u = (i - 1) / math.max(half - 1, 1)
    local a = u * TAU * TA.Turns + (second and math.pi or 0)
    return Vector3.new(math.cos(a), -1 + 2 * u, math.sin(a))
end)
AddShape("Torus", function(i, n) local t = (i - 1) / n * TAU local u = t * math.max(1, math.floor(TA.Turns)) local r = 0.72 + 0.28 * math.cos(u) return Vector3.new(r * math.cos(t), 0.28 * math.sin(u), r * math.sin(t)) end, true)
AddShape("Galaxy", function(i, n)
    local arms = math.min(n, math.clamp(TA.Rows, 2, 8))
    local k = (i - 1) % arms
    local r = math.sqrt((math.floor((i - 1) / arms) + 0.5) / (math.floor((n - k - 1) / arms) + 1))
    local a = r * TAU * TA.Turns + k / arms * TAU
    return Vector3.new(math.cos(a) * r, math.sin(r * math.pi * 4 + k) * 0.12, math.sin(a) * r)
end)
AddShape("Grid", function(i, n) local r, c, w = Row(i, n, TA.Rows) return Vector3.new(w == 1 and 0 or -1 + 2 * c / (w - 1), 0, TA.Rows == 1 and 0 or -1 + 2 * r / (TA.Rows - 1)) end)
AddShape("Wall", function(i, n) local r, c, w = Row(i, n, TA.Rows) return Vector3.new(w == 1 and 0 or -1 + 2 * c / (w - 1), TA.Rows == 1 and 0 or -1 + 2 * r / (TA.Rows - 1), 0) end)
AddShape("Ring Stack", function(i, n) local rr = math.min(TA.Rows, math.max(1, math.floor(n / 3))) local r, c, w = Row(i, n, rr) local y = rr == 1 and 0 or -1 + 2 * r / (rr - 1) local a = c / w * TAU local rad = 1 - math.abs(y) * 0.18 return Vector3.new(math.cos(a) * rad, y, math.sin(a) * rad) end)

local function GetShape(count)
    local sh = TAShapes[TA.Shape] or TAShapes.Circle
    local rows = math.clamp(math.floor(TA.Rows), 1, math.max(count, 1))
    local turns = math.max(TA.Turns, 0)
    local c = TACache
    if c.Shape == sh and c.Count == count and c.Rows == rows and c.Turns == turns then return c.Points end
    local pts
    if type(sh.Gen) == "table" then pts = GetPath(sh.Gen, count, sh.Closed)
    else
        local samples = sh.Closed ~= nil and math.max(192, count * 4) or count
        local raw = table.create(samples)
        for i = 1, samples do raw[i] = sh.Gen(i, samples) end
        pts = sh.Closed == nil and raw or GetPath(raw, count, sh.Closed)
    end
    c.Shape, c.Count, c.Rows, c.Turns, c.Points = sh, count, rows, turns, pts
    return pts
end

local function TAGetRoot(model)
    if not model or not model.Parent then return end
    if model.Name:find("K4", 1, true) then return end
    if AK.Shuriken == model or (GU.S and GU.S.Obj == model) then return end
    local root = TA.Roots[model]
    if not (root and root.Parent and (root == model or root:IsDescendantOf(model))) then
        root = nil
        if model:FindFirstChildOfClass("Humanoid") then return end
        if model:IsA("BasePart") then root = model
        elseif model:IsA("Model") then root = FindNicePart(model) or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart") end
    end
    if not root or root.Anchored then return end
    local ar = root.AssemblyRootPart or root
    local char = localPlayer.Character
    if char and ar:IsDescendantOf(char) then return end
    if ar ~= model and not ar:IsDescendantOf(model) then return end
    if TA.Roots[model] and TA.Roots[model] ~= ar and TA.Movers[model] then
        local m = TA.Movers[model] m.Pos:Destroy() m.Ori:Destroy() m.Att:Destroy() TA.Movers[model] = nil
    end
    TA.Roots[model] = ar
    return ar
end
local function TASetCollisions(model, m, canCollide)
    if canCollide == nil then
        for p, v in pairs(m.Parts) do if p.Parent then p.CanCollide = v end end
        table.clear(m.Parts) return
    end
    for _, p in ipairs(model:GetDescendants()) do
        if p:IsA("BasePart") then if m.Parts[p] == nil then m.Parts[p] = p.CanCollide end p.CanCollide = canCollide end
    end
end
local function TAClearMover(model)
    local m = TA.Movers[model] if not m then return end
    TASetCollisions(model, m, nil) m.Pos:Destroy() m.Ori:Destroy() m.Att:Destroy()
    TA.Movers[model] = nil
end
local function TAEnsureMover(model, root)
    local m = TA.Movers[model]
    if m and (m.Root ~= root or m.Att.Parent ~= root) then TAClearMover(model) m = nil end
    if not m then
        local att = Instance.new("Attachment") att.Name = "K4AuraAtt" att.Parent = root
        local ap = Instance.new("AlignPosition")
        ap.Name = "K4AuraPos" ap.Attachment0 = att ap.Mode = Enum.PositionAlignmentMode.OneAttachment
        ap.ApplyAtCenterOfMass = true ap.MaxForce = math.huge ap.MaxVelocity = math.huge ap.RigidityEnabled = false ap.Parent = root
        local ao = Instance.new("AlignOrientation")
        ao.Name = "K4AuraOri" ao.Attachment0 = att ao.Mode = Enum.OrientationAlignmentMode.OneAttachment
        ao.MaxTorque = math.huge ao.MaxAngularVelocity = math.huge ao.RigidityEnabled = false ao.Parent = root
        m = { Root = root, Att = att, Pos = ap, Ori = ao, Parts = {} }
        TA.Movers[model] = m
    end
    if m.Resp ~= TA.Responsiveness then
        m.Pos.Responsiveness = TA.Responsiveness m.Ori.Responsiveness = math.max(TA.Responsiveness - 10, 10) m.Resp = TA.Responsiveness
    end
    if m.Col ~= TA.Collisions then TASetCollisions(model, m, TA.Collisions) m.Col = TA.Collisions end
    return m
end
local function TARemoveModel(model, release)
    local idx = table.find(TA.Models, model)
    if idx then table.remove(TA.Models, idx) end
    TA.Set[model] = nil
    local root = TA.Roots[model]
    TAClearMover(model)
    if release and root and root.Parent and R.DestroyGrabLine then
        task.delay(0.1, function() if root.Parent and not TA.Set[model] then R.DestroyGrabLine:FireServer(root) end end)
    end
    TA.Roots[model] = nil
end
local function TAAddModel(model, needOwn, timeout)
    if unloaded or TA.Set[model] or not model.Parent or not model:IsA("Model") then return end
    if TA.OwnOnly then
        local inv = MyInventory()
        if not (inv and model:IsDescendantOf(inv)) then return end
    end
    if TA.LimitEnabled and #TA.Models >= TA.Limit then return end
    local root = TAGetRoot(model) if not root then return end
    if needOwn and not IsPartOwner(root) then
        if not SNO(root, timeout or 0.35) then return end
        if TAGetRoot(model) ~= root then return end
    end
    if TA.Set[model] or (TA.LimitEnabled and #TA.Models >= TA.Limit) then return end
    table.insert(TA.Models, model) TA.Set[model] = true
    return true
end
local function TAClearAll(release)
    for i = #TA.Models, 1, -1 do TARemoveModel(TA.Models[i], release) end
    for m in pairs(table.clone(TA.Movers)) do TAClearMover(m) end
end
local function TATrim() while TA.LimitEnabled and #TA.Models > TA.Limit do TARemoveModel(TA.Models[#TA.Models], true) end end

local MapFolders = { "Balloons", "Cave", "Cubes", "Drawers", "Farm", "Food", "Furniture", "Glass Boxes", "Ladders",
    "Large Animals", "Lincoln Planks", "Music", "NOT New", "Other", "Pallets", "Robloxians", "Rollers" }
local function TAInventories()
    local list = {} local own = MyInventory()
    if own then list[#list + 1] = own end
    if TA.OwnOnly then return list end
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= localPlayer then local f = workspace:FindFirstChild(p.Name .. "SpawnedInToys") if f then list[#list + 1] = f end end
    end
    local items = workspace:FindFirstChild("PlotItems")
    if items then for _, f in ipairs(items:GetChildren()) do if f ~= own then list[#list + 1] = f end end end
    for _, n in ipairs(MapFolders) do local f = workspace:FindFirstChild(n) if f then list[#list + 1] = f end end
    return list
end
local function TAScan()
    local _, root = Char() if not root then return end
    local lim = TA.Distance ^ 2
    for _, inv in ipairs(TAInventories()) do
        for _, model in ipairs(inv:GetChildren()) do
            if not TA.Enabled or unloaded then return end
            if model:IsA("Model") and not TA.Set[model] then
                local r = TAGetRoot(model)
                if r then
                    local d = r.Position - root.Position
                    if d:Dot(d) <= lim then TAAddModel(model, true, 0.25) end
                end
            end
        end
    end
end
local function TACenter(root)
    local c
    if TA.PosType == "Custom Pos" then c = TA.CustomPos * CFrame.new(TA.Off)
    else c = root.CFrame * CFrame.new(TA.Off) end
    return c * CFrame.Angles(math.rad(TA.Rot.X), math.rad(TA.Rot.Y), math.rad(TA.Rot.Z))
end
local function TAStep(dt)
    local _, root, hum = Char()
    if not (root and hum and hum.Health > 0) or #TA.Models == 0 then
        for m in pairs(table.clone(TA.Movers)) do TAClearMover(m) end TA.MovePhase = 0 return
    end
    local valid, roots = {}, {}
    local i = 1
    while i <= #TA.Models do
        local model = TA.Models[i]
        local r = model.Parent and TAGetRoot(model)
        local ok = r and IsPartOwner(r)
        if r and not ok and SNO(r, 0.18) then ok = TAGetRoot(model) == r end
        if not TA.Enabled or unloaded then for m in pairs(table.clone(TA.Movers)) do TAClearMover(m) end return end
        if TA.Models[i] == model then
            if ok then valid[#valid + 1] = model roots[#roots + 1] = r i += 1
            else TARemoveModel(model, false) end
        end
    end
    local n = #valid
    if n == 0 then return end
    if TA.AutoRotate then TA.ShapePhase = (TA.ShapePhase + TA.RotSpeed * dt) % TAU end
    if TA.AutoMove then TA.MovePhase = (TA.MovePhase + TA.MoveSpeed * dt) % n else TA.MovePhase = 0 end
    if TA.Bob then TA.BobPhase = (TA.BobPhase + TA.BobSpeed * dt) % TAU else TA.BobPhase = 0 end
    local center = TACenter(root)
    if TA.Bob then center *= CFrame.new(0, math.sin(TA.BobPhase) * TA.BobHeight, 0) end
    local pts = GetShape(n) local np = #pts
    if np == 0 then return end
    local spin = TA.AutoRotate and CFrame.Angles(0, TA.ShapePhase, 0) or CFrame.identity
    local rad = TA.Radius * TA.Spacing
    for k = 1, n do
        local p
        if TA.AutoMove and np > 1 then
            local f = k + TA.MovePhase local fl = math.floor(f)
            p = pts[(fl - 1) % np + 1]:Lerp(pts[fl % np + 1], f - fl)
        else p = pts[(k - 1) % np + 1] end
        if TA.AutoRotate then p = spin * p end
        local goal = center * CFrame.new(Vector3.new(p.X * rad, p.Y * TA.Height, p.Z * rad))
        local m = TAEnsureMover(valid[k], roots[k])
        if m then
            if m.Target ~= goal.Position then m.Pos.Position = goal.Position m.Target = goal.Position end
            local look = TA.FaceCenter and (center.Position - goal.Position)
            local ori = (look and look:Dot(look) > 0.0025) and CFrame.lookAt(Vector3.zero, look) or goal.Rotation
            if m.TOri ~= ori then m.Ori.CFrame = ori m.TOri = ori end
        end
    end
end
local taStep
local function SetToysAura(on)
    TA.Enabled = on and not unloaded
    if taStep then taStep:Disconnect() taStep = nil end
    TA.ScanToken = (TA.ScanToken or 0) + 1
    if not TA.Enabled then TAClearAll(true) TA.MovePhase = 0 return end
    taStep = RunService.Heartbeat:Connect(function(dt)
        if TA.Updating then return end
        TA.Updating = true
        local ok, err = pcall(TAStep, dt)
        TA.Updating = false
        if not ok then warn("[ToysAura] " .. tostring(err)) end
    end)
    local my = TA.ScanToken
    task.spawn(function()
        while TA.Enabled and TA.ScanToken == my and not unloaded do
            if TA.GrabType == "Aura" then pcall(TAScan) end
            task.wait(0.15)
        end
    end)
end
track(workspace.ChildAdded:Connect(function(child)
    if unloaded or not TA.Enabled or TA.GrabType ~= "Grab" or child.Name ~= "GrabParts" then return end
    local gp = child:WaitForChild("GrabPart", 0.1)
    local weld = gp and gp:WaitForChild("WeldConstraint", 0.1)
    local part1 = weld and weld.Part1
    if not (part1 and part1:IsA("BasePart") and not part1.Anchored) then return end
    local model = part1.Parent
    local map = workspace:FindFirstChild("Map")
    if not (model and model:IsA("Model")) or (map and part1:IsDescendantOf(map)) then return end
    if TA.Set[model] then TARemoveModel(model, false)
    elseif TAAddModel(model, false) and R.DestroyGrabLine then R.DestroyGrabLine:FireServer(part1) end
end))
local function UnloadAura() pcall(SetToysAura, false) pcall(TAClearAll, true) end

--====================================================================
-- CUSTOM PALLETS (texturas, decals, auras nos toys e Lock Pallet)
--====================================================================
local Pallets = {}
do
    local Pal = { Enabled = false, AuraEnabled = true, LightEnabled = true, AuraSize = 1.5,
        TextureName = "Madeira", DecalName = "Trollface", AuraName = "Raio Azul" }

    local textureList = {
        { name = "Madeira", type = "Material", material = Enum.Material.WoodPlanks },
        { name = "Concreto", type = "Material", material = Enum.Material.Concrete },
        { name = "Metal", type = "Material", material = Enum.Material.Metal },
        { name = "Lava", type = "Texture", id = "rbxassetid://4512463057" },
        { name = "Study", type = "Texture", id = "rbxassetid://14905298636" },
    }
    local decalList = {
        { name = "Trollface", id = "rbxassetid://17170545190" },
        { name = "Homem Boca Aberta", id = "rbxassetid://11818627057" },
        { name = "Dog", id = "rbxassetid://9835676490" },
        { name = "Bob Esponja", id = "rbxassetid://10729455634" },
        { name = "Cat", id = "rbxassetid://9142678935" },
        { name = "Dog 2", id = "rbxassetid://6818722699" },
        { name = "Nenhum", id = "" },
    }
    local auraList = {
        { name = "Raio Azul", color = Color3.fromRGB(0, 170, 255), id = "rbxassetid://5833323391" },
        { name = "Raio Branco", color = Color3.fromRGB(255, 255, 255), id = "rbxassetid://5833323391" },
        { name = "Raio Roxo", color = Color3.fromRGB(200, 0, 255), id = "rbxassetid://5833323391" },
        { name = "Fogo", color = Color3.fromRGB(255, 80, 0), id = "FIRE_SPECIAL" },
    }
    Pallets.TextureNames, Pallets.DecalNames, Pallets.AuraNames = {}, {}, {}
    for _, t in ipairs(textureList) do table.insert(Pallets.TextureNames, t.name) end
    for _, d in ipairs(decalList) do table.insert(Pallets.DecalNames, d.name) end
    for _, a in ipairs(auraList) do table.insert(Pallets.AuraNames, a.name) end

    local function findByName(list, name)
        for _, v in ipairs(list) do if v.name == name then return v end end
        return list[1]
    end

    local appliedModels, activeAuras = {}, {}
    local folderConn, workspaceConn

    local function cleanID(id)
        if not id or id == "" then return "" end
        local num = string.match(id, "%d+")
        return num and ("rbxassetid://" .. num) or id
    end

    local function createAura(part)
        if not Pal.AuraEnabled or not part or not part.Parent or unloaded then return end
        local auraData = findByName(auraList, Pal.AuraName)
        local items = {}
        if Pal.LightEnabled then
            local light = Instance.new("PointLight")
            light.Color = auraData.color light.Range = 10 + (Pal.AuraSize * 5) light.Brightness = 2 + Pal.AuraSize light.Parent = part
            table.insert(items, { light = light })
        end
        if auraData.id == "FIRE_SPECIAL" then
            local fire = Instance.new("Fire")
            fire.Size = Pal.AuraSize * 3 fire.Heat = 10 fire.Color = auraData.color fire.Parent = part
            table.insert(items, { fire = fire })
        else
            local size = part.Size local count = 0
            local function makeTrail(p1, p2)
                local a1, a2 = Instance.new("Attachment"), Instance.new("Attachment")
                a1.Position, a2.Position = p1, p2 a1.Parent, a2.Parent = part, part
                local trail = Instance.new("Trail")
                trail.Attachment0, trail.Attachment1 = a1, a2
                trail.Texture = cleanID(auraData.id)
                trail.Color = ColorSequence.new(auraData.color)
                trail.LightEmission = 1 trail.LightInfluence = 0 trail.Lifetime = 0.8 trail.MinLength = 0.1
                trail.WidthScale = NumberSequence.new({ NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(1, 0) })
                trail.FaceCamera = true trail.Parent = part
                count += 1
                table.insert(items, { trail = trail, a1 = a1, a2 = a2, baseA1 = p1, baseA2 = p2, index = count })
            end
            for i = 1, 4 do
                local sx = (i == 1 or i == 4) and 1 or -1
                local sz = (i == 1 or i == 2) and 1 or -1
                makeTrail(Vector3.new(sx * size.X / 2, size.Y / 2 + Pal.AuraSize, sz * size.Z / 2),
                          Vector3.new(sx * size.X / 2, -size.Y / 2 - Pal.AuraSize, sz * size.Z / 2))
            end
            for i = 1, 3 do
                local zPos = (i - 2) * (size.Z / 4)
                makeTrail(Vector3.new(-size.X / 2 - Pal.AuraSize, 0, zPos), Vector3.new(size.X / 2 + Pal.AuraSize, 0, zPos))
                local xPos = (i - 2) * (size.X / 4)
                makeTrail(Vector3.new(xPos, 0, -size.Z / 2 - Pal.AuraSize), Vector3.new(xPos, 0, size.Z / 2 + Pal.AuraSize))
            end
            local vib
            vib = RunService.Heartbeat:Connect(function()
                if unloaded or not part.Parent or not activeAuras[part] then if vib then vib:Disconnect() end return end
                local t = tick() * 15
                for _, it in ipairs(activeAuras[part].items) do
                    if it.trail and it.a1 and it.a2 then
                        it.a1.Position = it.baseA1 + Vector3.new(math.sin(t + it.index * 2) * 0.25, math.cos(t * 1.1 + it.index) * 0.25, math.sin(t * 0.9 + it.index) * 0.25)
                        it.a2.Position = it.baseA2 + Vector3.new(math.cos(t + it.index * 3) * 0.25, math.sin(t * 1.2 + it.index) * 0.25, math.cos(t * 0.8 + it.index) * 0.25)
                    end
                end
            end)
            table.insert(items, { connection = vib })
        end
        activeAuras[part] = { items = items }
    end
    local function removeAura(part)
        local rec = activeAuras[part] if not rec then return end
        for _, it in ipairs(rec.items) do
            if it.trail then it.trail:Destroy() end
            if it.a1 then it.a1:Destroy() end
            if it.a2 then it.a2:Destroy() end
            if it.light then it.light:Destroy() end
            if it.fire then it.fire:Destroy() end
            if it.connection then it.connection:Disconnect() end
        end
        activeAuras[part] = nil
    end
    local function applyTextureToModel(model)
        local sel = findByName(textureList, Pal.TextureName)
        for _, child in ipairs(model:GetDescendants()) do
            if child:IsA("BasePart") and not child.Name:find("CustomDecalCanvas") then
                for _, c in ipairs(child:GetChildren()) do if c.Name == "CustomTexture" then c:Destroy() end end
                if sel.type == "Material" then child.Material = sel.material
                else
                    child.Material = Enum.Material.SmoothPlastic
                    for _, face in ipairs(Enum.NormalId:GetEnumItems()) do
                        local tex = Instance.new("Texture")
                        tex.Name = "CustomTexture" tex.Texture = cleanID(sel.id) tex.Face = face tex.Parent = child
                    end
                end
            end
        end
    end
    local function applyDecalToModel(model)
        local old1, old2 = model:FindFirstChild("CustomDecalCanvasTop"), model:FindFirstChild("CustomDecalCanvasBot")
        if old1 then old1:Destroy() end
        if old2 then old2:Destroy() end
        local dec = findByName(decalList, Pal.DecalName)
        if not dec.id or dec.id == "" then return end
        local primary = model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
        if not primary then return end
        local cf, size = model:GetBoundingBox()
        local localCf = primary.CFrame:ToObjectSpace(cf)
        local function makeCanvas(name, offset, extraRot)
            local canvas = Instance.new("Part")
            canvas.Name = name
            canvas.Size = Vector3.new(size.X * 0.98, 0.05, size.Z * 0.98)
            canvas.CFrame = primary.CFrame * localCf * CFrame.new(0, offset, 0) * (extraRot or CFrame.new())
            canvas.Transparency = 1 canvas.Anchored = false canvas.CanCollide = false canvas.CanQuery = false
            canvas.CanTouch = false canvas.Massless = true canvas.CastShadow = false canvas.Parent = model
            local weld = Instance.new("Weld")
            weld.Part0 = primary weld.Part1 = canvas weld.C0 = primary.CFrame:ToObjectSpace(canvas.CFrame) weld.Parent = primary
            local sgui = Instance.new("SurfaceGui")
            sgui.Face = Enum.NormalId.Top sgui.AlwaysOnTop = true sgui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling sgui.Parent = canvas
            local img = Instance.new("ImageLabel")
            img.Size = UDim2.new(1, 0, 1, 0) img.BackgroundTransparency = 1 img.Image = cleanID(dec.id) img.ScaleType = Enum.ScaleType.Stretch img.Parent = sgui
        end
        makeCanvas("CustomDecalCanvasTop", (size.Y / 2) + 0.15)
        makeCanvas("CustomDecalCanvasBot", -(size.Y / 2) - 0.15, CFrame.Angles(math.rad(180), 0, 0))
    end
    local function updateAllTextures() for m in pairs(appliedModels) do applyTextureToModel(m) end end
    local function updateAllDecals() for m in pairs(appliedModels) do applyDecalToModel(m) end end
    local function updateAllAuras() for part in pairs(table.clone(activeAuras)) do removeAura(part) createAura(part) end end
    local function applyVisualsToModel(model)
        if unloaded or not Pal.Enabled or appliedModels[model] then return end
        applyTextureToModel(model) applyDecalToModel(model)
        local primary = model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
        if primary and Pal.AuraEnabled then createAura(primary) end
        appliedModels[model] = true
    end
    local function processObject(obj)
        if unloaded or not Pal.Enabled then return end
        if obj:IsA("Model") then
            if obj.Name:find("Pallet") or obj.Name:find("Ladder") or obj.Name:find("SpawnedInToys") then applyVisualsToModel(obj) end
        elseif obj:IsA("BasePart") then
            if obj.Name:find("Pallet") or obj.Name:find("Ladder") then if Pal.AuraEnabled then createAura(obj) end end
        end
    end
    local function watchPlayerFolder()
        if unloaded then return end
        local folder = workspace:FindFirstChild(localPlayer.Name .. "SpawnedInToys")
        if not folder then task.wait(1) return watchPlayerFolder() end
        for _, child in ipairs(folder:GetChildren()) do processObject(child) end
        if folderConn then folderConn:Disconnect() end
        folderConn = folder.ChildAdded:Connect(function(child) task.wait(0.2) processObject(child) end)
    end
    local function clearAll()
        for part in pairs(table.clone(activeAuras)) do removeAura(part) end
        for model in pairs(appliedModels) do
            local c1, c2 = model:FindFirstChild("CustomDecalCanvasTop"), model:FindFirstChild("CustomDecalCanvasBot")
            if c1 then c1:Destroy() end
            if c2 then c2:Destroy() end
            for _, child in ipairs(model:GetDescendants()) do
                if child:IsA("BasePart") then
                    child.Material = Enum.Material.Plastic
                    for _, c in ipairs(child:GetChildren()) do if c.Name == "CustomTexture" then c:Destroy() end end
                end
            end
        end
        table.clear(appliedModels)
    end
    local function reapplyAll() clearAll() for _, part in ipairs(workspace:GetDescendants()) do processObject(part) end end

    function Pallets.SetEnabled(v)
        Pal.Enabled = v and not unloaded
        if Pal.Enabled then task.spawn(watchPlayerFolder) reapplyAll() else clearAll() end
    end
    function Pallets.SetTexture(n) Pal.TextureName = n if Pal.Enabled then updateAllTextures() end end
    function Pallets.SetDecal(n) Pal.DecalName = n if Pal.Enabled then updateAllDecals() end end
    function Pallets.SetAura(n) Pal.AuraName = n if Pal.Enabled then updateAllAuras() end end
    function Pallets.SetAuraEnabled(v)
        Pal.AuraEnabled = v
        if not v then for part in pairs(table.clone(activeAuras)) do removeAura(part) end
        else for model in pairs(appliedModels) do
                local p = model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
                if p and not activeAuras[p] then createAura(p) end
            end
        end
    end
    function Pallets.SetLight(v) Pal.LightEnabled = v updateAllAuras() end
    function Pallets.SetAuraSize(v) Pal.AuraSize = v updateAllAuras() end
    function Pallets.Reapply() reapplyAll() end

    workspaceConn = workspace.DescendantAdded:Connect(function(desc)
        if unloaded or not Pal.Enabled then return end
        task.wait(0.2) processObject(desc)
    end)

    --// LOCK PALLET -----------------------------------------------------
    local LastPallet = nil
    local lastPalletFolderConn

    local function TrackPalletSpawn(obj)
        if obj and obj:IsA("Model") and obj.Name:find("Pallet") then
            LastPallet = obj
        end
    end
    local function WatchLastPallet()
        if unloaded then return end
        local folder = MyInventory()
        if not folder then task.delay(1, WatchLastPallet) return end
        for _, child in ipairs(folder:GetChildren()) do TrackPalletSpawn(child) end
        if lastPalletFolderConn then lastPalletFolderConn:Disconnect() end
        lastPalletFolderConn = folder.ChildAdded:Connect(TrackPalletSpawn)
    end
    task.spawn(WatchLastPallet)

    local function GetPalletCenter(pallet)
        if not pallet or not pallet.Parent then return end
        local ok, cf, size = pcall(function() return pallet:GetBoundingBox() end)
        if ok and cf and size then
            return Vector3.new(cf.Position.X, cf.Position.Y + size.Y / 2 + 3, cf.Position.Z)
        end
        local part = FindNicePart(pallet) or pallet.PrimaryPart
        if part then return part.Position + Vector3.new(0, 3, 0) end
    end

    local LP = { Enabled = false, Active = false }
    local lpConn, lpCharConn
    local lpSavedWalk, lpSavedJump

    local function LockHumanoid(hum)
        if not hum then return end
        lpSavedWalk, lpSavedJump = hum.WalkSpeed, hum.JumpPower
        hum.WalkSpeed = 0
        hum.JumpPower = 0
    end
    local function UnlockHumanoid(hum)
        if not hum then return end
        hum.WalkSpeed = lpSavedWalk or 16
        hum.JumpPower = lpSavedJump or 50
    end

    function Pallets.SetLockPallet(on)
        on = on and not unloaded
        if not on then
            LP.Enabled = false
            if lpConn then lpConn:Disconnect() lpConn = nil end
            if lpCharConn then lpCharConn:Disconnect() lpCharConn = nil end
            if LP.Active then
                local _, _, hum = Char()
                UnlockHumanoid(hum)
            end
            LP.Active = false
            return true
        end

        if not LastPallet or not LastPallet.Parent then
            Notify("Nenhum pallet spawnado ainda!")
            return false
        end
        local char, root, hum = Char()
        if not (char and root and hum) then
            Notify("Personagem não encontrado.")
            return false
        end

        LP.Enabled = true
        LockHumanoid(hum)
        LP.Active = true

        if lpConn then lpConn:Disconnect() end
        lpConn = RunService.Heartbeat:Connect(function()
            if unloaded or not LP.Enabled then
                if lpConn then lpConn:Disconnect() lpConn = nil end
                return
            end
            local _, r, h = Char()
            if not (r and h) or h.Health <= 0 then return end
            if not LastPallet or not LastPallet.Parent then
                Notify("Pallet travado foi destruído, destravando.")
                Pallets.SetLockPallet(false)
                if UIRef.LockPallet then UIRef.LockPallet:Set(false) end
                return
            end
            local center = GetPalletCenter(LastPallet)
            if center then
                local look = r.CFrame.LookVector
                r.CFrame = CFrame.lookAt(center, center + Vector3.new(look.X, 0, look.Z))
                ResetVelocity(r)
            end
        end)

        if lpCharConn then lpCharConn:Disconnect() end
        lpCharConn = track(localPlayer.CharacterAdded:Connect(function(newChar)
            if not LP.Enabled then return end
            task.wait(0.5)
            local newHum = newChar:FindFirstChildOfClass("Humanoid")
            if newHum then LockHumanoid(newHum) end
        end))

        Notify("Travado no centro do último pallet!")
        return true
    end

    function Pallets.Unload()
        Pal.Enabled = false
        if folderConn then folderConn:Disconnect() end
        if workspaceConn then workspaceConn:Disconnect() end
        if lastPalletFolderConn then lastPalletFolderConn:Disconnect() end
        pcall(Pallets.SetLockPallet, false)
        clearAll()
    end
end

--====================================================================
-- UI
--====================================================================
local ACCENT = Color3.fromRGB(35, 145, 255)
local C_BG, C_HEAD, C_SIDE = Color3.fromRGB(16, 16, 20), Color3.fromRGB(22, 22, 28), Color3.fromRGB(20, 20, 25)
local C_ROW, C_TEXT, C_DIM = Color3.fromRGB(28, 28, 35), Color3.fromRGB(240, 240, 245), Color3.fromRGB(150, 150, 165)

local function new(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props or {}) do o[k] = v end
    o.Parent = parent
    return o
end
local function round(parent, r) return new("UICorner", { CornerRadius = UDim.new(0, r or 6) }, parent) end
local function tween(o, t, props) TweenService:Create(o, TweenInfo.new(t, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props):Play() end

local gui = new("ScreenGui", { Name = "K4LiteMenu", ResetOnSpawn = false, DisplayOrder = 999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling }, gethui())
local main = new("Frame", { Size = UDim2.fromOffset(500, 420), Position = UDim2.new(0.5, -250, 0.5, -210), BackgroundColor3 = C_BG, ClipsDescendants = true, BorderSizePixel = 0 }, gui)
round(main, 10)
new("UIStroke", { Color = Color3.fromRGB(45, 45, 58), Thickness = 1 }, main)
local scale = new("UIScale", { Scale = 1 }, main)

local header = new("Frame", { Size = UDim2.new(1, 0, 0, 38), BackgroundColor3 = C_HEAD, BorderSizePixel = 0 }, main)
new("Frame", { Size = UDim2.fromOffset(4, 38), BackgroundColor3 = ACCENT, BorderSizePixel = 0 }, header)
new("TextLabel", {
    Text = "<b>K4HUB</b> Lite  <font color='#8a8a9a'>Aim • Defesa • Aura • Pallets • Clutch</font>", RichText = true,
    Size = UDim2.new(1, -90, 1, 0), Position = UDim2.fromOffset(14, 0), BackgroundTransparency = 1,
    TextColor3 = C_TEXT, Font = Enum.Font.GothamMedium, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left,
}, header)
local function headBtn(text, x)
    local b = new("TextButton", { Text = text, Size = UDim2.fromOffset(26, 26), Position = UDim2.new(1, x, 0.5, -13), BackgroundColor3 = C_ROW, TextColor3 = C_TEXT, Font = Enum.Font.GothamBold, TextSize = 14, AutoButtonColor = false }, header)
    round(b, 6) return b
end
local btnMin, btnClose = headBtn("–", -64), headBtn("✕", -34)

local body = new("Frame", { Size = UDim2.new(1, 0, 1, -38), Position = UDim2.fromOffset(0, 38), BackgroundTransparency = 1 }, main)
local side = new("ScrollingFrame", { Size = UDim2.new(0, 120, 1, 0), BackgroundColor3 = C_SIDE, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = ACCENT, AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new() }, body)
new("UIListLayout", { Padding = UDim.new(0, 4) }, side)
new("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8) }, side)
local pagesHolder = new("Frame", { Size = UDim2.new(1, -120, 1, 0), Position = UDim2.fromOffset(120, 0), BackgroundTransparency = 1 }, body)

do
    local dragging, start, startPos
    track(header.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging, start, startPos = true, i.Position, main.Position
            i.Changed:Connect(function() if i.UserInputState == Enum.UserInputState.End then dragging = false end end)
        end
    end))
    track(UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - start
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end))
end

local minimized = false
local fullSize = main.Size
btnMin.MouseButton1Click:Connect(function()
    minimized = not minimized
    btnMin.Text = minimized and "+" or "–"
    if minimized then
        body.Visible = false
        tween(main, 0.2, { Size = UDim2.fromOffset(fullSize.X.Offset, 38) })
    else
        tween(main, 0.2, { Size = fullSize })
        task.delay(0.15, function() if not minimized then body.Visible = true end end)
    end
end)

local pages, tabButtons = {}, {}
local function ShowTab(name)
    for n, p in pairs(pages) do p.Visible = (n == name) end
    for n, b in pairs(tabButtons) do tween(b, 0.15, { BackgroundColor3 = n == name and ACCENT or C_ROW, TextColor3 = n == name and Color3.new(1, 1, 1) or C_DIM }) end
end
local function NewTab(name)
    local b = new("TextButton", { Text = name, Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = C_ROW, TextColor3 = C_DIM, Font = Enum.Font.GothamMedium, TextSize = 12, AutoButtonColor = false, TextTruncate = Enum.TextTruncate.AtEnd }, side)
    round(b, 6)
    local p = new("ScrollingFrame", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ScrollBarThickness = 3, ScrollBarImageColor3 = ACCENT, AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new() }, pagesHolder)
    new("UIListLayout", { Padding = UDim.new(0, 6) }, p)
    new("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 12), PaddingBottom = UDim.new(0, 10) }, p)
    pages[name], tabButtons[name] = p, b
    b.MouseButton1Click:Connect(function() ShowTab(name) end)
    return p
end

local Binds = {}
local MenuKey = Enum.KeyCode.RightShift
local listening

local Reg, RegOrder, RegCount = {}, {}, {}
local function RegKey(prefix, text)
    local base = prefix .. ":" .. text
    RegCount[base] = (RegCount[base] or 0) + 1
    return RegCount[base] > 1 and (base .. "#" .. RegCount[base]) or base
end
local function Register(key, get, set) Reg[key] = { get = get, set = set } table.insert(RegOrder, key) end

local function MakeBind(parent, rightOffset, action, defaultKey, id)
    local entry = { key = defaultKey, action = action }
    table.insert(Binds, entry)
    local b = new("TextButton", { Text = defaultKey and defaultKey.Name or "None", Size = UDim2.fromOffset(62, 22), Position = UDim2.new(1, rightOffset, 0.5, -11), BackgroundColor3 = Color3.fromRGB(38, 38, 48), TextColor3 = C_DIM, Font = Enum.Font.Gotham, TextSize = 11, AutoButtonColor = false, ClipsDescendants = true }, parent)
    round(b, 5)
    function entry.setKey(key) entry.key = key b.Text = key and key.Name or "None" b.TextColor3 = C_DIM end
    b.MouseButton1Click:Connect(function()
        b.Text = "..." b.TextColor3 = ACCENT
        listening = function(key) if key == Enum.KeyCode.Escape then entry.setKey(nil) else entry.setKey(key) end end
    end)
    if id then
        Register(RegKey("K", id), function() return entry.key and entry.key.Name or "None" end, function(v)
            local ok, k = pcall(function() return Enum.KeyCode[v] end)
            entry.setKey(v ~= "None" and ok and k or nil)
        end)
    end
    return entry, b
end

local function AddSection(page, text)
    new("TextLabel", { Text = text:upper(), Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1, TextColor3 = ACCENT, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, page)
end
local function AddLabel(page, text)
    return new("TextLabel", { Text = text, Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1, TextColor3 = C_DIM, Font = Enum.Font.Gotham, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left }, page)
end

local function AddToggle(page, text, callback, bindable)
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C_ROW }, page)
    round(row, 7)
    new("TextLabel", { Text = text, Size = UDim2.new(1, -130, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, TextColor3 = C_TEXT, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, row)
    local sw = new("TextButton", { Text = "", Size = UDim2.fromOffset(38, 20), Position = UDim2.new(1, -46, 0.5, -10), BackgroundColor3 = Color3.fromRGB(50, 50, 62), AutoButtonColor = false }, row)
    round(sw, 10)
    local knob = new("Frame", { Size = UDim2.fromOffset(14, 14), Position = UDim2.fromOffset(3, 3), BackgroundColor3 = Color3.new(1, 1, 1) }, sw)
    round(knob, 7)
    local obj = { Value = false }
    function obj:Set(v)
        local ok = callback(v)
        if v and ok == false then v = false end
        obj.Value = v
        tween(sw, 0.15, { BackgroundColor3 = v and ACCENT or Color3.fromRGB(50, 50, 62) })
        tween(knob, 0.15, { Position = v and UDim2.fromOffset(21, 3) or UDim2.fromOffset(3, 3) })
    end
    sw.MouseButton1Click:Connect(function() obj:Set(not obj.Value) end)
    if bindable ~= false then MakeBind(row, -116, function() obj:Set(not obj.Value) end, nil, text) end
    Register(RegKey("T", text), function() return obj.Value end, function(v) v = v == true if v ~= obj.Value then obj:Set(v) end end)
    return obj
end

local function AddButton(page, text, callback, bindable)
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C_ROW }, page)
    round(row, 7)
    local b = new("TextButton", { Text = text, Size = UDim2.new(1, bindable and -84 or -12, 0, 24), Position = UDim2.fromOffset(6, 5), BackgroundColor3 = Color3.fromRGB(38, 38, 48), TextColor3 = C_TEXT, Font = Enum.Font.GothamMedium, TextSize = 12, AutoButtonColor = false }, row)
    round(b, 5)
    b.MouseEnter:Connect(function() tween(b, 0.1, { BackgroundColor3 = ACCENT }) end)
    b.MouseLeave:Connect(function() tween(b, 0.1, { BackgroundColor3 = Color3.fromRGB(38, 38, 48) }) end)
    b.MouseButton1Click:Connect(callback)
    if bindable then MakeBind(row, -70, callback, nil, text) end
    return b
end

local function AddSlider(page, text, min, max, default, decimals, callback, suffix)
    suffix = suffix or ""
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 46), BackgroundColor3 = C_ROW }, page)
    round(row, 7)
    new("TextLabel", { Text = text, Size = UDim2.new(1, -90, 0, 20), Position = UDim2.fromOffset(10, 4), BackgroundTransparency = 1, TextColor3 = C_TEXT, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, row)
    local valLbl = new("TextLabel", { Size = UDim2.fromOffset(80, 20), Position = UDim2.new(1, -90, 0, 4), BackgroundTransparency = 1, TextColor3 = ACCENT, Font = Enum.Font.GothamMedium, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Right }, row)
    local bar = new("TextButton", { Text = "", Size = UDim2.new(1, -20, 0, 6), Position = UDim2.fromOffset(10, 31), BackgroundColor3 = Color3.fromRGB(45, 45, 58), AutoButtonColor = false }, row)
    round(bar, 3)
    local fill = new("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = ACCENT, BorderSizePixel = 0 }, bar)
    round(fill, 3)
    local knob = new("Frame", { Size = UDim2.fromOffset(12, 12), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), BackgroundColor3 = Color3.new(1, 1, 1) }, bar)
    round(knob, 6)
    local m = 10 ^ decimals
    local obj = { Value = default }
    function obj:Set(v, silent)
        v = math.clamp(math.floor(v * m + 0.5) / m, min, max)
        obj.Value = v
        local a = (v - min) / (max - min)
        fill.Size = UDim2.fromScale(a, 1) knob.Position = UDim2.fromScale(a, 0.5)
        valLbl.Text = tostring(v) .. suffix
        if not silent then callback(v) end
    end
    local dragging = false
    local function fromInput(x) local a = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1) obj:Set(min + (max - min) * a) end
    bar.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = true fromInput(i.Position.X) end end)
    track(UIS.InputChanged:Connect(function(i) if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then fromInput(i.Position.X) end end))
    track(UIS.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end end))
    obj:Set(default, true)
    Register(RegKey("S", text), function() return obj.Value end, function(v) v = tonumber(v) if v then obj:Set(v) end end)
    return obj
end

local function AddCycle(page, text, options, callback, noSave)
    local idx = 1
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C_ROW }, page)
    round(row, 7)
    new("TextLabel", { Text = text, Size = UDim2.new(1, -130, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, TextColor3 = C_TEXT, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, row)
    local b = new("TextButton", { Text = options[1] or "—", Size = UDim2.fromOffset(100, 24), Position = UDim2.new(1, -108, 0.5, -12), BackgroundColor3 = Color3.fromRGB(38, 38, 48), TextColor3 = ACCENT, Font = Enum.Font.GothamMedium, TextSize = 12, AutoButtonColor = false, TextTruncate = Enum.TextTruncate.AtEnd }, row)
    round(b, 5)
    local obj = { Value = options[1] }
    local function apply(silent)
        b.Text = obj.Value or "—"
        if not silent then callback(obj.Value) end
    end
    function obj:Set(v)
        local i = table.find(options, v)
        if not i then return end
        idx = i obj.Value = options[i] apply()
    end
    function obj:SetOptions(list, keep)
        options = list
        local i = keep and table.find(list, keep)
        idx = i or (#list > 0 and 1 or 0)
        obj.Value = idx > 0 and list[idx] or nil
        apply(true)
    end
    b.MouseButton1Click:Connect(function()
        if #options == 0 then return end
        idx = idx % #options + 1 obj.Value = options[idx] apply()
    end)
    if not noSave then Register(RegKey("C", text), function() return obj.Value end, function(v) obj:Set(v) end) end
    return obj
end

local function AddInput(page, text, placeholder, callback)
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C_ROW }, page)
    round(row, 7)
    new("TextLabel", { Text = text, Size = UDim2.new(0, 110, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, TextColor3 = C_TEXT, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, row)
    local box = new("TextBox", { Text = "", PlaceholderText = placeholder, Size = UDim2.new(1, -128, 0, 24), Position = UDim2.fromOffset(120, 5), BackgroundColor3 = Color3.fromRGB(38, 38, 48), TextColor3 = C_TEXT, PlaceholderColor3 = C_DIM, Font = Enum.Font.Gotham, TextSize = 12, ClearTextOnFocus = false, ClipsDescendants = true }, row)
    round(box, 5)
    box:GetPropertyChangedSignal("Text"):Connect(function() callback(box.Text) end)
    return box
end

----------------------------------------------------------------------
-- Páginas
----------------------------------------------------------------------
local pSilent = NewTab("Silent Aim")
local pPass = NewTab("Gamepasses")
local pCam = NewTab("Câmera / FOV")
local pDef = NewTab("Defesa")
local pAK = NewTab("Anti Kick/Lag")
local pTP = NewTab("Teleport")
local pTA = NewTab("Toys Aura")
local pPal = NewTab("Pallets")
local pSet = NewTab("Config")

-- Silent Aim
AddSection(pSilent, "Silent Aim")
AddToggle(pSilent, "Silent Aim", SetSilentAim)
local statusLbl = AddLabel(pSilent, "Método: ...")
onStatus = function() statusLbl.Text = "Método: " .. (State.RaycastActive and "Game Raycast" or "Hitbox (compatibilidade)") end
onStatus()
AddToggle(pSilent, "Ignorar Whitelist", function(v) Config.IgnoreWhitelisted = v Refresh() end, false):Set(true)
AddToggle(pSilent, "Só alvos selecionados", function(v) Config.TargetsOnly = v Refresh() end)
AddSection(pSilent, "FOV do Silent Aim")
AddToggle(pSilent, "Mostrar círculo FOV", function(v) Config.ShowFOV = v UpdateFOV() end)
AddSlider(pSilent, "Raio do FOV", 10, 400, Config.Radius, 0, function(v) Config.Radius = v UpdateFOV() end, " px")
AddSlider(pSilent, "Tamanho da hitbox", 1, 30, Config.HitboxSize, 0, function(v) Config.HitboxSize = v Refresh() end, " studs")
AddSection(pSilent, "Alvos (mire com o mouse)")
AddButton(pSilent, "Adicionar/remover alvo na mira", function()
    local p = playerUnderMouse() if not p then Notify("Nenhum jogador na mira.") return end
    SelectedTargets[p] = not SelectedTargets[p] or nil
    Notify((SelectedTargets[p] and "Alvo adicionado: " or "Alvo removido: ") .. p.Name) Refresh()
end, true)
AddButton(pSilent, "Whitelist na mira", function()
    local p = playerUnderMouse() if not p then Notify("Nenhum jogador na mira.") return end
    Whitelisted[p] = not Whitelisted[p] or nil
    Notify((Whitelisted[p] and "Whitelist +: " or "Whitelist -: ") .. p.Name) Refresh()
end, true)
AddButton(pSilent, "Limpar alvos e whitelist", function() table.clear(SelectedTargets) table.clear(Whitelisted) Refresh() end)

-- Gamepasses
AddSection(pPass, "Further Reach")
AddToggle(pPass, "Further Reach Line", SetFurtherReach)
AddSection(pPass, "Gradient Line")
AddToggle(pPass, "Gradient Line", SetGradient)
AddCycle(pPass, "Paleta", PaletteNames, function(n) Gradient.Palette = n end)
AddSlider(pPass, "Intervalo de atualização", 0.1, 2, Gradient.Delay, 1, function(v) Gradient.Delay = v end, " s")
AddSection(pPass, "Faster Escape")
AddToggle(pPass, "Faster Escape", function(v) Escape.Enabled = v end)
AddSlider(pPass, "Tempo para escapar", 0, 12, Escape.Time, 0, function(v) Escape.Time = v end, " s")

-- Câmera
AddSection(pCam, "Campo de visão")
AddToggle(pCam, "FOV customizado", function(v) Cam.Enabled = v end)
AddSlider(pCam, "FOV da câmera", 30, 120, Cam.FOV, 0, function(v) Cam.FOV = v end, "°")
AddSection(pCam, "Zoom")
AddToggle(pCam, "Zoom", function(v) Cam.Zoom = v end)
AddSlider(pCam, "FOV do zoom", 5, 70, Cam.ZoomFOV, 0, function(v) Cam.ZoomFOV = v end, "°")

-- Defesa
AddSection(pAK, "Anti Kick")
AddToggle(pAK, "Anti Kick (shuriken)", SetAntiKick)
AddSlider(pAK, "Transparência da shuriken", 0, 1, AK.Transparency, 2, function(v) AK.Transparency = v end)
AddToggle(pAK, "[Break PCLD] Anti Kick", SetAntiKick2)
AddLabel(pAK, "O Break PCLD mata seu boneco 2x ao ligar.")
AddSection(pAK, "Auto Reset (kick flags)")
AddToggle(pAK, "Auto Reset", function(v) KickFlags.Auto = v end, false):Set(true)
AddToggle(pAK, "Sair após 4 flags", function(v) KickFlags.Leave = v end, false):Set(true)
AddSection(pAK, "Anti Lag")
UIRef.AntiLag = AddToggle(pAK, "Anti Lag (linha / sticky)", SetAntiLag)
AddToggle(pAK, "Auto Anti Lag (FPS baixo)", function(v) AL.Auto = v end, false):Set(true)
AddSlider(pAK, "Sensibilidade", 1, 30, AL.Sens, 0, function(v) AL.Sens = v end, " FPS")

AddSection(pDef, "Anti Grab")
AddToggle(pDef, "Anti Grab", SetAntiGrab)
AddCycle(pDef, "Tipo", { "Normal", "No Ragdoll", "Anti-Kill" }, function(n) AG.Type = n end)
AddSection(pDef, "Gucci Anti Grab")
UIRef.Gucci = AddToggle(pDef, "[GUCCI] Anti Grab", SetGucci)
local gucciMap = { Blobman = "CreatureBlobman", Tractor = "TractorGreen", Train = "Train", Sleigh = "SantaSleigh" }
AddCycle(pDef, "Veículo", { "Blobman", "Tractor", "Train", "Sleigh" }, function(n) GU.Type = gucciMap[n] GU.Warned = nil end)
AddSection(pDef, "Proteções")
AddToggle(pDef, "Anti Blobman", SetAntiBlobman)
AddToggle(pDef, "Anti Explosion", function(v) AE.Enabled = v end)
AddToggle(pDef, "Anti Burn", function(v) ABurn.Enabled = v end)
AddToggle(pDef, "Anti Sticky", SetAntiSticky)
AddToggle(pDef, "Anti Snowball", SetAntiSnowball)
AddToggle(pDef, "Anti Paint", SetAntiPaint)
AddToggle(pDef, "Anti Poison", SetAntiPoison)
AddSection(pDef, "Void")
AddToggle(pDef, "Anti Void", SetAntiVoid)
AddToggle(pDef, "Disable Void", SetDisableVoid)
AddSection(pDef, "Extra")
AddToggle(pDef, "Loop TP (não ser pego)", SetLoopTP)
AddSection(pDef, "Auto Clutch")
AddToggle(pDef, "Auto Clutch", SetAutoClutch)
AddSlider(pDef, "Sensibilidade de queda", -150, -10, AC.Threshold, 0, function(v) AC.Threshold = v end, " v/s")
AddSlider(pDef, "Tempo congelado", 0.2, 3, AC.FreezeTime, 1, function(v) AC.FreezeTime = v end, " s")
AddSlider(pDef, "Cooldown entre clutches", 0.5, 10, AC.Cooldown, 1, function(v) AC.Cooldown = v end, " s")
AddToggle(pDef, "Só ativar no ar (ignora chão)", function(v) AC.GroundCheck = v end, false):Set(true)
AddButton(pDef, "Forçar Clutch Agora", function() task.spawn(DoAutoClutch) end, true)

-- Teleport
AddSection(pTP, "Click Teleport")
local tpBtn = AddButton(pTP, "Teleportar para a mira", DoClickTP, true)
Binds[#Binds].setKey(Enum.KeyCode.Z)
AddToggle(pTP, "Ctrl + Clique teleporta", function(v) ClickTP.Ctrl = v end, false)
AddToggle(pTP, "Teleporte suave", function(v) ClickTP.Smooth = v end, false):Set(true)
AddSection(pTP, "Locais do mapa")
do
    local places, names = {}, {}
    local wp = workspace:FindFirstChild("Waypoints")
    if wp then for _, c in ipairs(wp:GetChildren()) do if c.Name ~= "CharacterWaypoint" and c:IsA("BasePart") then places[c.Name] = c table.insert(names, c.Name) end end end
    local sl = workspace:FindFirstChild("SpawnLocation")
    if sl then places["Spawn"] = sl table.insert(names, "Spawn") end
    if #names > 0 then
        local selPlace = AddCycle(pTP, "Local", names, function() end)
        AddButton(pTP, "Teleportar para o local", function()
            local _, root = Char() local p = places[selPlace.Value]
            if root and p then TP(root, p.CFrame + Vector3.new(0, 10, 0)) end
        end, true)
    else AddLabel(pTP, "Nenhum local encontrado.") end
end

-- Toys Aura
AddSection(pTA, "Toys Aura")
UIRef.TA = AddToggle(pTA, "Ativar Toys Aura", SetToysAura)
AddCycle(pTA, "Forma", TAShapeNames, function(n) TA.Shape = n end)
AddCycle(pTA, "Pegar toys por", { "Aura", "Grab", "None" }, function(n) TA.GrabType = n end)
AddSlider(pTA, "Distância para pegar", 5, 60, TA.Distance, 0, function(v) TA.Distance = v end, " studs")
AddToggle(pTA, "Só meu inventário", function(v) TA.OwnOnly = v end, false)
AddToggle(pTA, "Limitar quantidade", function(v) TA.LimitEnabled = v TATrim() end, false)
AddSlider(pTA, "Limite de toys", 1, 100, TA.Limit, 0, function(v) TA.Limit = v TATrim() end)
AddButton(pTA, "Pegar todos os meus toys", function()
    task.spawn(function()
        local inv = MyInventory() if not inv then return end
        for _, m in ipairs(inv:GetChildren()) do if m:IsA("Model") then TAAddModel(m, true, 0.25) end end
    end)
end, true)
AddButton(pTA, "Soltar todos os toys", function() TAClearAll(true) end, true)
AddSection(pTA, "Tamanho da forma")
AddSlider(pTA, "Raio", 5, 200, TA.Radius, 0, function(v) TA.Radius = v end)
AddSlider(pTA, "Altura", 0, 200, TA.Height, 0, function(v) TA.Height = v end)
AddSlider(pTA, "Espaçamento", 0.25, 3, TA.Spacing, 2, function(v) TA.Spacing = v end)
AddSlider(pTA, "Linhas (Rows)", 1, 20, TA.Rows, 0, function(v) TA.Rows = v table.clear(TACache) end)
AddSlider(pTA, "Voltas (Turns)", 0, 12, TA.Turns, 1, function(v) TA.Turns = v table.clear(TACache) end)
AddSection(pTA, "Movimento")
AddToggle(pTA, "Girar forma", function(v) TA.AutoRotate = v end)
AddSlider(pTA, "Velocidade de giro", 0.1, 20, TA.RotSpeed, 1, function(v) TA.RotSpeed = v end)
AddToggle(pTA, "Toys percorrem a forma", function(v) TA.AutoMove = v end)
AddSlider(pTA, "Velocidade de percurso", 0.1, 25, TA.MoveSpeed, 1, function(v) TA.MoveSpeed = v end)
AddToggle(pTA, "Flutuar (Bob)", function(v) TA.Bob = v end)
AddSlider(pTA, "Altura do Bob", 0, 50, TA.BobHeight, 1, function(v) TA.BobHeight = v end)
AddSlider(pTA, "Velocidade do Bob", 0.1, 12, TA.BobSpeed, 1, function(v) TA.BobSpeed = v end)
AddToggle(pTA, "Toys olham pro centro", function(v) TA.FaceCenter = v end, false):Set(true)
AddToggle(pTA, "Colisões", function(v) TA.Collisions = v end, false)
AddSlider(pTA, "Responsividade", 10, 200, TA.Responsiveness, 0, function(v) TA.Responsiveness = v end)
AddSection(pTA, "Posição")
AddCycle(pTA, "Centro da forma", { "You", "Custom Pos" }, function(n) TA.PosType = n end)
AddButton(pTA, "Definir posição atual como custom", function()
    local _, root = Char() if root then TA.CustomPos = CFrame.new(root.Position) Notify("Posição custom salva") end
end, true)
AddSlider(pTA, "Offset X", -100, 100, 0, 0, function(v) TA.Off = Vector3.new(v, TA.Off.Y, TA.Off.Z) end)
AddSlider(pTA, "Offset Y", -100, 100, TA.Off.Y, 0, function(v) TA.Off = Vector3.new(TA.Off.X, v, TA.Off.Z) end)
AddSlider(pTA, "Offset Z", -100, 100, 0, 0, function(v) TA.Off = Vector3.new(TA.Off.X, TA.Off.Y, v) end)
AddSlider(pTA, "Rotação X", -180, 180, 0, 0, function(v) TA.Rot = Vector3.new(v, TA.Rot.Y, TA.Rot.Z) end, "°")
AddSlider(pTA, "Rotação Y", -180, 180, 0, 0, function(v) TA.Rot = Vector3.new(TA.Rot.X, v, TA.Rot.Z) end, "°")
AddSlider(pTA, "Rotação Z", -180, 180, 0, 0, function(v) TA.Rot = Vector3.new(TA.Rot.X, TA.Rot.Y, v) end, "°")

-- Pallets
AddSection(pPal, "Custom Pallets")
AddToggle(pPal, "Ativar Pallets", Pallets.SetEnabled)
AddCycle(pPal, "Textura", Pallets.TextureNames, Pallets.SetTexture)
AddCycle(pPal, "Decal", Pallets.DecalNames, Pallets.SetDecal)
AddSection(pPal, "Aura do Pallet")
AddToggle(pPal, "Aura ativada", Pallets.SetAuraEnabled, false):Set(true)
AddToggle(pPal, "Luz da aura", Pallets.SetLight, false):Set(true)
AddCycle(pPal, "Tipo de aura", Pallets.AuraNames, Pallets.SetAura)
AddSlider(pPal, "Tamanho da aura", 0.5, 5, 1.5, 1, Pallets.SetAuraSize)
AddSection(pPal, "Lock Pallet")
UIRef.LockPallet = AddToggle(pPal, "Travar no último pallet", Pallets.SetLockPallet, false)
AddLabel(pPal, "Trava você no centro do último pallet que apareceu no seu inventário. WalkSpeed e JumpPower ficam em 0 enquanto estiver ligado.")
AddSection(pPal, "Ações")
AddButton(pPal, "Reaplicar em todos os toys", Pallets.Reapply, true)

--====================================================================
-- CONFIGS (salvar / carregar)
--====================================================================
local FS = writefile and readfile and isfile and isfolder and makefolder and listfiles and delfile
local DIR, CFG = "K4HubLite", "K4HubLite/configs"
local AUTO = DIR .. "/autoload.txt"
local Ignore = { ["T:[Break PCLD] Anti Kick"] = true, ["T:Loop TP (não ser pego)"] = true, ["T:Travar no último pallet"] = true }
local cfgSelected, cfgList, autoLbl, delArmed

local function ensureDirs() if not isfolder(DIR) then makefolder(DIR) end if not isfolder(CFG) then makefolder(CFG) end end
local function cleanName(n) n = tostring(n or ""):gsub("[^%w%-_ ]", ""):gsub("^%s+", ""):gsub("%s+$", "") return n end
local function cfgPath(n) return CFG .. "/" .. n .. ".json" end

local function Collect()
    local values = {}
    for _, k in ipairs(RegOrder) do
        if not Ignore[k] then
            local ok, v = pcall(Reg[k].get)
            if ok and v ~= nil then values[k] = v end
        end
    end
    return { version = 1, values = values, pos = { main.Position.X.Scale, main.Position.X.Offset, main.Position.Y.Scale, main.Position.Y.Offset } }
end
local function Apply(data)
    if type(data) ~= "table" or type(data.values) ~= "table" then return false end
    task.spawn(function()
        for _, k in ipairs(RegOrder) do
            local v = data.values[k]
            if v ~= nil and not Ignore[k] and Reg[k] then
                local ok, err = pcall(Reg[k].set, v)
                if not ok then warn("[Config] " .. k .. ": " .. tostring(err)) end
            end
        end
        local p = data.pos
        if type(p) == "table" and #p == 4 then main.Position = UDim2.new(p[1], p[2], p[3], p[4]) end
    end)
    return true
end
local function ListConfigs()
    local out = {} if not FS then return out end
    pcall(function() ensureDirs() for _, f in ipairs(listfiles(CFG)) do local n = f:match("([^/\\]+)%.json$") if n then table.insert(out, n) end end end)
    table.sort(out, function(a, b) return a:lower() < b:lower() end)
    return out
end
local function SaveConfig(name)
    if not FS then return false, "Executor sem writefile/readfile." end
    name = cleanName(name) if name == "" then return false, "Digite um nome para a config." end
    local ok, err = pcall(function() ensureDirs() writefile(cfgPath(name), HttpService:JSONEncode(Collect())) end)
    if not ok then return false, tostring(err) end
    return true, name
end
local function LoadConfig(name)
    if not FS then return false, "Executor sem suporte a arquivos." end
    if not name or name == "" then return false, "Selecione uma config." end
    local ok, data = pcall(function()
        if not isfile(cfgPath(name)) then error("Config não existe.") end
        return HttpService:JSONDecode(readfile(cfgPath(name)))
    end)
    if not ok then return false, tostring(data) end
    if not Apply(data) then return false, "Arquivo inválido." end
    return true
end
local function GetAutoload()
    if FS and isfile(AUTO) then
        local ok, n = pcall(readfile, AUTO)
        if ok and n and n ~= "" and isfile(cfgPath(n)) then return n end
    end
end
local function RefreshAutoLabel() if autoLbl then autoLbl.Text = "Autoload: " .. (GetAutoload() or "nenhum") end end
local function RefreshList(keep)
    if cfgList then
        cfgList:SetOptions(ListConfigs(), keep)
        cfgSelected = cfgList.Value
    end
    RefreshAutoLabel()
end
local function AutoLoadConfig()
    local n = GetAutoload()
    if n then local ok, msg = LoadConfig(n) Notify(ok and ("Config carregada: " .. n) or ("Falha no autoload: " .. tostring(msg))) end
end

AddSection(pSet, "Menu")
do
    local row = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C_ROW }, pSet)
    round(row, 7)
    new("TextLabel", { Text = "Tecla para abrir/fechar o menu", Size = UDim2.new(1, -90, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, TextColor3 = C_TEXT, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left }, row)
    local b = new("TextButton", { Text = MenuKey.Name, Size = UDim2.fromOffset(78, 22), Position = UDim2.new(1, -86, 0.5, -11), BackgroundColor3 = Color3.fromRGB(38, 38, 48), TextColor3 = ACCENT, Font = Enum.Font.GothamMedium, TextSize = 11, AutoButtonColor = false }, row)
    round(b, 5)
    b.MouseButton1Click:Connect(function()
        b.Text = "..."
        listening = function(key) if key ~= Enum.KeyCode.Escape then MenuKey = key end b.Text = MenuKey.Name end
    end)
    Register("M:MenuKey", function() return MenuKey.Name end, function(v)
        local ok, k = pcall(function() return Enum.KeyCode[v] end)
        if ok and k then MenuKey = k b.Text = k.Name end
    end)
end
AddSlider(pSet, "Tamanho do menu", 0.7, 1.4, 1, 2, function(v) scale.Scale = v end, "x")
AddSlider(pSet, "Transparência do menu", 0, 0.6, 0, 2, function(v) main.BackgroundTransparency = v end)

AddSection(pSet, "Configurações salvas")
if not FS then AddLabel(pSet, "Seu executor não suporta arquivos (writefile).") end
local typedName = ""
AddInput(pSet, "Nome da config", "ex: minha config", function(t) typedName = t end)
AddButton(pSet, "Criar / salvar com esse nome", function()
    local ok, res = SaveConfig(typedName)
    if ok then Notify("Config salva: " .. res) RefreshList(res) else Notify(tostring(res)) end
end)
cfgList = AddCycle(pSet, "Configs salvas", ListConfigs(), function(n) cfgSelected = n end, true)
cfgSelected = cfgList.Value
AddButton(pSet, "Carregar config selecionada", function()
    local ok, msg = LoadConfig(cfgSelected)
    Notify(ok and ("Config carregada: " .. tostring(cfgSelected)) or tostring(msg))
end)
AddButton(pSet, "Sobrescrever config selecionada", function()
    if not cfgSelected then return Notify("Selecione uma config.") end
    local ok, res = SaveConfig(cfgSelected)
    Notify(ok and ("Sobrescrita: " .. res) or tostring(res))
end)
AddButton(pSet, "Deletar config (clique 2x)", function()
    if not cfgSelected then return Notify("Selecione uma config.") end
    if delArmed ~= cfgSelected then
        delArmed = cfgSelected Notify("Clique de novo para deletar: " .. cfgSelected)
        task.delay(2.5, function() delArmed = nil end) return
    end
    delArmed = nil
    local ok, err = pcall(function() delfile(cfgPath(cfgSelected)) if GetAutoload() == cfgSelected then delfile(AUTO) end end)
    Notify(ok and ("Deletada: " .. cfgSelected) or tostring(err))
    RefreshList()
end)
AddButton(pSet, "Atualizar lista", function() RefreshList(cfgSelected) end)

AddSection(pSet, "Autoload")
autoLbl = AddLabel(pSet, "Autoload: nenhum")
AddButton(pSet, "Definir selecionada como autoload", function()
    if not cfgSelected then return Notify("Selecione uma config.") end
    local ok, err = pcall(function() ensureDirs() writefile(AUTO, cfgSelected) end)
    Notify(ok and ("Autoload: " .. cfgSelected) or tostring(err)) RefreshAutoLabel()
end)
AddButton(pSet, "Remover autoload", function() pcall(function() if isfile(AUTO) then delfile(AUTO) end end) RefreshAutoLabel() end)

AddSection(pSet, "Exportar")
AddButton(pSet, "Copiar config atual (JSON)", function()
    if setclipboard then setclipboard(HttpService:JSONEncode(Collect())) Notify("JSON copiado.") else Notify("Executor sem setclipboard.") end
end)
RefreshAutoLabel()

--====================================================================
-- UNLOAD
--====================================================================
local function Unload()
    if unloaded then return end
    unloaded = true
    pcall(SetFurtherReach, false)
    Gradient.Enabled, Escape.Enabled, Cam.Enabled, Cam.Zoom = false, false, false, false
    pcall(function() local cam = workspace.CurrentCamera if Cam.Original then cam.FieldOfView = Cam.Original end end)
    pcall(UnloadDefense)
    pcall(UnloadAura)
    pcall(Pallets.Unload)
    SetSilentAim(false)
    for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
    fovGui:Destroy()
    gui:Destroy()
    env.K4LiteRunning = false
    env.K4Lite = nil
end
AddButton(pSet, "Descarregar script (Unload)", Unload)
btnClose.MouseButton1Click:Connect(Unload)

track(UIS.InputBegan:Connect(function(input, gp)
    if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
    if listening then local cb = listening listening = nil cb(input.KeyCode) return end
    if gp then return end
    if input.KeyCode == MenuKey then gui.Enabled = not gui.Enabled return end
    for _, b in ipairs(Binds) do if b.key == input.KeyCode then task.spawn(b.action) end end
end))

ShowTab("Silent Aim")
env.K4Lite = { Unload = Unload, Config = Config, Pallets = Pallets }
task.defer(AutoLoadConfig)
Notify("Carregado! Abra/feche o menu com " .. MenuKey.Name)

end)

if not __ok then
    warn("[K4HUB Lite] Falha ao carregar: " .. tostring(__err))
    CleanupOrphans()
    env.K4LiteRunning = false
    env.K4Lite = nil
end
