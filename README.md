# A-Nice-Script-3-
This makes a message that says Everyone is nice and im a nice scripter ducky
-- ServerScriptService > MessageServer.lua

local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- RemoteEvent
local event = Instance.new("RemoteEvent")
event.Name = "GlobalMessageEvent"
event.Parent = ReplicatedStorage

event.OnServerEvent:Connect(function(player)
	for _, plr in pairs(game.Players:GetPlayers()) do
		local gui = Instance.new("ScreenGui")
		gui.Name = "GlobalMessageGui"
		gui.Parent = plr:WaitForChild("PlayerGui")

		local label = Instance.new("TextLabel")
		label.Parent = gui
		label.Size = UDim2.new(1, 0, 0, 60)
		label.Position = UDim2.new(0, 0, 0.1, 0)
		label.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
		label.BackgroundTransparency = 0.2
		label.TextColor3 = Color3.fromRGB(255, 255, 255)
		label.TextScaled = true
		label.Font = Enum.Font.SourceSansBold
		label.Text = "Everyone is best and I'm a nice scripter — Ducky 🦆"

		-- auto remove
		task.delay(5, function()
			gui:Destroy()
		end)
	end
end)
