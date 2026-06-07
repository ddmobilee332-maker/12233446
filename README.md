local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Raygun Legit Hub (Wall Check 100%)",
   LoadingTitle = "Loading Premium Script...",
   LoadingSubtitle = "by Gemini AI",
   ConfigurationSaving = { Enabled = false },
   Discord = { Enabled = false },
   KeySystem = false
})

-- Variables & Services
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

-- Toggles Control
local ShootEnemyEnabled = false
local ShootAllEnabled = false
local EnemyESPEnabled = false
local AllESPEnabled = false

-- Colors Control
local EnemyESPColor = Color3.fromRGB(255, 0, 0)
local AllESPColor = Color3.fromRGB(0, 255, 0)

-- [[ ฟังก์ชันเช็คกำแพงและสิ่งกีดขวาง (Raycast Check) ]]
local function isTargetVisible(targetCharacter)
    local localChar = LocalPlayer.Character
    if not localChar or not localChar:FindFirstChild("HumanoidRootPart") then return false end
    if not targetCharacter or not targetCharacter:FindFirstChild("HumanoidRootPart") then return false end
    
    local startPos = localChar.HumanoidRootPart.Position
    local endPos = targetCharacter.HumanoidRootPart.Position
    local direction = endPos - startPos
    
    -- สร้าง Parameter สำหรับการตรวจจับ Raycast
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    -- ไม่เอาตัวเราเอง และไม่เอาตัวเป้าหมายมาคิดเป็นกำแพง
    raycastParams.FilterDescendantsInstances = {localChar, targetCharacter}
    raycastParams.IgnoreWater = true
    
    local raycastResult = Workspace:Raycast(startPos, direction, raycastParams)
    
    -- ถ้า raycastResult เป็น nil แปลว่าระหว่างทางโล่งมาก ไม่มีอะไรบังเลย ยิงโดน 100%
    if raycastResult == nil then
        return true
    end
    
    return false -- มีกำแพงหรือสิ่งกีดขวางบังอยู่
end

-- [[ ฟังก์ชันหาศัตรูที่ใกล้ที่สุด + เช็คกำแพง ]]
local function getClosestEnemy()
    local closestTarget = nil
    local shortestDistance = math.huge
    local character = LocalPlayer.Character
    
    if character and character:FindFirstChild("HumanoidRootPart") then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Team ~= LocalPlayer.Team then
                local enemyChar = player.Character
                if enemyChar and enemyChar:FindFirstChild("HumanoidRootPart") and enemyChar:FindFirstChild("Humanoid") and enemyChar.Humanoid.Health > 0 then
                    -- เช็คกำแพงก่อน ถ้าไม่ผ่านข้ามไปเลย
                    if isTargetVisible(enemyChar) then
                        local distance = (character.HumanoidRootPart.Position - enemyChar.HumanoidRootPart.Position).Magnitude
                        if distance < shortestDistance then
                            shortestDistance = distance
                            closestTarget = enemyChar
                        end
                    end
                end
            end
        end
    end
    return closestTarget
end

-- [[ ฟังก์ชันหาผู้เล่นทุกคนที่ใกล้ที่สุด + เช็คกำแพง ]]
local function getClosestAnyone()
    local closestTarget = nil
    local shortestDistance = math.huge
    local character = LocalPlayer.Character
    
    if character and character:FindFirstChild("HumanoidRootPart") then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                local tChar = player.Character
                if tChar and tChar:FindFirstChild("HumanoidRootPart") and tChar:FindFirstChild("Humanoid") and tChar.Humanoid.Health > 0 then
                    -- เช็คกำแพng
                    if isTargetVisible(tChar) then
                        local distance = (character.HumanoidRootPart.Position - tChar.HumanoidRootPart.Position).Magnitude
                        if distance < shortestDistance then
                            shortestDistance = distance
                            closestTarget = tChar
                        end
                    end
                end
            end
        end
    end
    return closestTarget
end

-- ฟังก์ชันดึงปืน Raygun
local function getRaygun()
    local char = LocalPlayer.Character
    if char and char:FindFirstChild("Raygun") then return char.Raygun end
    return nil
end

--- 🚀 สร้างหน้าต่างเมนู (Tabs) 🚀 ---
local CombatTab = Window:CreateTab("Combat Options", 4483362458)
local VisualTab = Window:CreateTab("Visuals (ESP)", 4483362458)

-- ==========================================
-- [ ฟังก์ชันที่ 1: ยิงเฉพาะฝั่งศัตรู + เช็คกำแพง ]
-- ==========================================
CombatTab:CreateToggle({
   Name = "Auto Shoot (Enemies Only + Wall Check)",
   CurrentValue = false,
   Flag = "ShootEnemyToggle",
   Callback = function(Value)
      ShootEnemyEnabled = Value
      if Value then ShootAllEnabled = false end -- ปิดอีกโหมดเพื่อไม่ให้สคริปต์ตีกัน
      
      task.spawn(function()
          while ShootEnemyEnabled do
              local gun = getRaygun()
              if gun and gun.Parent == LocalPlayer.Character then
                  local target = getClosestEnemy()
                  if target then
                      local targetPos = target.HumanoidRootPart.Position
                      local args = { Vector3.new(targetPos.X, targetPos.Y, targetPos.Z) }
                      
                      local gunServer = gun:FindFirstChild("GunServer")
                      if gunServer then
                          if gunServer:FindFirstChild("ShootStart") then gunServer.ShootStart:FireServer(unpack(args)) end
                          if gunServer:FindFirstChild("Lock") then gunServer.Lock:FireServer() end
                      end
                  end
              end
              task.wait(0.1)
          end
      end)
   end,
})

-- ==========================================
-- [ ฟังก์ชันที่ 2: ยิงทุกคนที่อยู่ใกล้ + เช็คกำแพง ]
-- ==========================================
CombatTab:CreateToggle({
   Name = "Auto Shoot (Everyone + Wall Check)",
   CurrentValue = false,
   Flag = "ShootAllToggle",
   Callback = function(Value)
      ShootAllEnabled = Value
      if Value then ShootEnemyEnabled = false end -- ปิดอีกโหมดเพื่อไม่ให้สคริปต์ตีกัน
      
      task.spawn(function()
          while ShootAllEnabled do
              local gun = getRaygun()
              if gun and gun.Parent == LocalPlayer.Character then
                  local target = getClosestAnyone()
                  if target then
                      local targetPos = target.HumanoidRootPart.Position
                      local args = { Vector3.new(targetPos.X, targetPos.Y, targetPos.Z) }
                      
                      local gunServer = gun:FindFirstChild("GunServer")
                      if gunServer then
                          if gunServer:FindFirstChild("ShootStart") then gunServer.ShootStart:FireServer(unpack(args)) end
                          if gunServer:FindFirstChild("Lock") then gunServer.Lock:FireServer() end
                      end
                  end
              end
              task.wait(0.1)
          end
      end)
   end,
})

-- ==========================================
-- ระบบโครงสร้าง ESP ทั้ง 2 รูปแบบ
-- ==========================================
local enemyBoxes = {}
local allBoxes = {}

-- สร้างลิสต์ ESP ไว้รอล่วงหน้า
local function setupESP(player)
    if player == LocalPlayer then return end
    
    -- กล่องสำหรับ Enemy
    local eBox = Drawing.new("Square")
    eBox.Visible = false
    eBox.Thickness = 2
    eBox.Filled = false
    enemyBoxes[player] = eBox
    
    -- กล่องสำหรับ ทุกคน (All)
    local aBox = Drawing.new("Square")
    aBox.Visible = false
    aBox.Thickness = 2
    aBox.Filled = false
    allBoxes[player] = aBox
    
    local connection
    connection = RunService.RenderStepped:Connect(function()
        local char = player.Character
        if not char or not char:FindFirstChild("HumanoidRootPart") or not char:FindFirstChild("Humanoid") or char.Humanoid.Health <= 0 then
            eBox.Visible = false
            aBox.Visible = false
            if not Players:FindFirstChild(player.Name) then
                eBox:Remove()
                aBox:Remove()
                connection:Disconnect()
            end
            return
        end
        
        local hrp = char.HumanoidRootPart
        local cam = workspace.CurrentCamera
        local vector, onScreen = cam:WorldToViewportPoint(hrp.Position)
        
        if onScreen then
            local scale = 1000 / vector.Z
            local size = Vector2.new(scale, scale * 1.5)
            local pos = Vector2.new(vector.X - size.X / 2, vector.Y - size.Y / 2)
            
            -- ==========================================
            -- [ ฟังก์ชันที่ 3: ESP มองฝั่งตรงข้าม ]
            -- ==========================================
            if EnemyESPEnabled and player.Team ~= LocalPlayer.Team then
                eBox.Size = size
                eBox.Position = pos
                eBox.Color = EnemyESPColor
                eBox.Visible = true
            else
                eBox.Visible = false
            end
            
            -- ==========================================
            -- [ ฟังก์ชันที่ 4: ESP มองทุกคน ]
            -- ==========================================
            if AllESPEnabled then
                aBox.Size = size
                aBox.Position = pos
                aBox.Color = AllESPColor
                aBox.Visible = true
            else
                aBox.Visible = false
            end
        else
            eBox.Visible = false
            aBox.Visible = false
        end
    end)
end

-- รันระบบตรวจจับผู้เล่นสำหรับ ESP
for _, player in pairs(Players:GetPlayers()) do setupESP(player) end
Players.PlayerAdded:Connect(setupESP)

-- UI สำหรับเปิดปิดและปรับสี ESP ทั้ง 2 แบบ
VisualTab:CreateSection("Enemy ESP Settings")
VisualTab:CreateToggle({
   Name = "Enable Enemy ESP",
   CurrentValue = false,
   Flag = "EnemyESPToggle",
   Callback = function(Value) EnemyESPEnabled = Value end,
})
VisualTab:CreateColorPicker({
    Name = "Enemy ESP Color",
    Default = Color3.fromRGB(255, 0, 0),
    Flag = "EnemyColorPicker",
    Callback = function(Value) EnemyESPColor = Value end
})

VisualTab:CreateSection("All Players ESP Settings")
VisualTab:CreateToggle({
   Name = "Enable All Players ESP",
   CurrentValue = false,
   Flag = "AllESPToggle",
   Callback = function(Value) AllESPEnabled = Value end,
})
VisualTab:CreateColorPicker({
    Name = "All Players ESP Color",
    Default = Color3.fromRGB(0, 255, 0),
    Flag = "AllColorPicker",
    Callback = function(Value) AllESPColor = Value end
})

Rayfield:LoadConfiguration()

