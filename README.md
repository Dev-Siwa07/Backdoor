-- Anti Backdoor Script
-- Place in ServerScriptService

local ALLOWED_OWNERS = {
	123456789 -- GANTI dengan UserId kamu
}

local suspiciousKeywords = {
	"require(%d+)",
	"loadstring",
	"getfenv",
	"setfenv",
	"http",
	"syn",
	"fluxus",
	"script%.Parent%s*=%s*nil"
}

local function isOwner(userId)
	for _, id in pairs(ALLOWED_OWNERS) do
		if id == userId then
			return true
		end
	end
	return false
end

local function scanScript(scriptObj)
	if not scriptObj:IsA("Script") and not scriptObj:IsA("LocalScript") then return end
	if not scriptObj.Source then return end

	for _, keyword in pairs(suspiciousKeywords) do
		if string.find(scriptObj.Source:lower(), keyword) then
			warn("⚠ BACKDOOR DETECTED:", scriptObj:GetFullName())
			scriptObj:Destroy()
			return
		end
	end
end

-- Scan existing scripts
for _, obj in pairs(game:GetDescendants()) do
	scanScript(obj)
end

-- Scan new scripts
game.DescendantAdded:Connect(function(obj)
	task.wait(0.1)
	scanScript(obj)
end)

print("✅ Anti Backdoor System Loaded")
