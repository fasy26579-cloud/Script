# Script
-- Пример легального скрипта для мини-игры local teleportPart = script.Parent  teleportPart.Touched:Connect(function(hit)     local humanoid = hit.Parent:FindFirstChild("Humanoid")     if humanoid then         -- Легальная телепортация в специальную зону         hit.Parent:SetPrimaryPartCFrame(CFrame.new(0, 50, 0))     end end)
