-- _G.Config = {
--     Check_Interval = 60,
--     Enable_Debug = false
-- }

local Collection = {} ; Collection.__index = Collection

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local LocalPlayer = Players.LocalPlayer

local InternalConfig = {
    Check_Interval = _G.Config["Check_Interval"] or 60,
    Enable_Debug = _G.Config["Enable_Debug"] or false
}

local DebugLogs = function(...) if InternalConfig.Enable_Debug then warn("[MoneyWatchdog]", ...) end end

local Watchdog_State = {
    Initial_Hand_Money = 0,
    Initial_Bank_Money = 0,
    Data_Module = nil,
    Net_Module = nil,
    Is_Initialized = false
}

function Collection:LoadRequiredModules()
    local modules_loaded = false
    
    xpcall(function()
        Watchdog_State.Data_Module = require(ReplicatedStorage.Modules.Core.Data)
        DebugLogs("Data Module loaded successfully")
    end, function(error_msg)
        DebugLogs("Failed to load Data Module:", error_msg)
    end)
    
    xpcall(function()
        Watchdog_State.Net_Module = require(ReplicatedStorage.Modules.Core.Net)
        DebugLogs("Net Module loaded successfully")
    end, function(error_msg)
        DebugLogs("Failed to load Net Module:", error_msg)
    end)
    
    modules_loaded = Watchdog_State.Data_Module ~= nil and Watchdog_State.Net_Module ~= nil
    return modules_loaded
end

function Collection:GetCurrentMoney()
    local hand_money, bank_money = 0, 0
    
    xpcall(function()
        if Watchdog_State.Data_Module and Watchdog_State.Data_Module.money then
            hand_money = tonumber(Watchdog_State.Data_Module.money.hand) or 0
            bank_money = tonumber(Watchdog_State.Data_Module.money.bank) or 0
        end
    end, DebugLogs)
    
    return hand_money, bank_money
end

function Collection:GetCharacterHealth()
    local health = 0
    
    xpcall(function()
        if LocalPlayer.Character then
            local humanoid = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if humanoid then
                health = humanoid.Health
            end
        end
    end, DebugLogs)
    
    return health
end

function Collection:SendDeathRequest()
    spawn(function()
        xpcall(function()
            DebugLogs("Sending death request...")
            if Watchdog_State.Net_Module then
                Watchdog_State.Net_Module.send("request_respawn")
                DebugLogs("Death request sent successfully")
            else
                error("Net Module not available")
            end
        end, DebugLogs)
    end)
end

function Collection:WaitForFullHealth()
    DebugLogs("Waiting for character health to reach 100...")
    local wait_timeout = 0
    local max_timeout = 60
    
    while wait_timeout < max_timeout do
        task.wait(1)
        wait_timeout = wait_timeout + 1
        local current_health = self:GetCharacterHealth()
        
        if current_health >= 100 then
            DebugLogs("Health restored to 100! (took " .. wait_timeout .. " seconds)")
            return true
        end
        
        if wait_timeout % 5 == 0 then
            DebugLogs("Current health: " .. current_health .. "/100")
        end
    end
    
    DebugLogs("WARNING: Health timeout - waited " .. max_timeout .. " seconds")
    return false
end

function Collection:InitializeWatchdog()
    spawn(function()
        xpcall(function()
            repeat task.wait() until LocalPlayer.Character
            
            local modules_loaded = self:LoadRequiredModules()
            if not modules_loaded then
                error("Cannot load required modules - Watchdog disabled")
                return
            end
            
            if Watchdog_State.Data_Module.connected then
                if not Watchdog_State.Data_Module.connected.get() then
                    DebugLogs("Waiting for data connection...")
                    Watchdog_State.Data_Module.on_connect(function()
                        DebugLogs("Data connected successfully!")
                        local hand, bank = self:GetCurrentMoney()
                        Watchdog_State.Initial_Hand_Money = hand
                        Watchdog_State.Initial_Bank_Money = bank
                        Watchdog_State.Is_Initialized = true
                        DebugLogs("Initial Money Saved → Hand=" .. hand .. " Bank=" .. bank)
                    end)
                else
                    DebugLogs("Data already connected")
                    local hand, bank = self:GetCurrentMoney()
                    Watchdog_State.Initial_Hand_Money = hand
                    Watchdog_State.Initial_Bank_Money = bank
                    Watchdog_State.Is_Initialized = true
                    DebugLogs("Initial Money Saved → Hand=" .. hand .. " Bank=" .. bank)
                end
            else
                DebugLogs("WARNING: No connected state - using direct read")
                local hand, bank = self:GetCurrentMoney()
                Watchdog_State.Initial_Hand_Money = hand
                Watchdog_State.Initial_Bank_Money = bank
                Watchdog_State.Is_Initialized = true
                DebugLogs("Initial Money Saved → Hand=" .. hand .. " Bank=" .. bank)
            end
        end, DebugLogs)
    end)
end

function Collection:StartMoneyCheckLoop()
    spawn(function()
        while true do
            xpcall(function()
                if not Watchdog_State.Is_Initialized then
                    task.wait(1)
                    return
                end
                
                task.wait(InternalConfig.Check_Interval)
                
                local current_hand, current_bank = self:GetCurrentMoney()
                DebugLogs("Money Check → Current: Hand=" .. current_hand .. " Bank=" .. current_bank .. " | Initial: Hand=" .. Watchdog_State.Initial_Hand_Money .. " Bank=" .. Watchdog_State.Initial_Bank_Money)
                
                if current_hand == Watchdog_State.Initial_Hand_Money and current_bank == Watchdog_State.Initial_Bank_Money then
                    DebugLogs("No money update detected in " .. InternalConfig.Check_Interval .. " seconds!")
                    self:SendDeathRequest()
                    
                    local health_restored = self:WaitForFullHealth()
                    
                    if health_restored then
                        local new_hand, new_bank = self:GetCurrentMoney()
                        Watchdog_State.Initial_Hand_Money = new_hand
                        Watchdog_State.Initial_Bank_Money = new_bank
                        DebugLogs("New Initial Money Set → Hand=" .. new_hand .. " Bank=" .. new_bank)
                        DebugLogs("Returning to money check loop...")
                    else
                        DebugLogs("WARNING: Failed to restore health, but continuing...")
                        local new_hand, new_bank = self:GetCurrentMoney()
                        Watchdog_State.Initial_Hand_Money = new_hand
                        Watchdog_State.Initial_Bank_Money = new_bank
                    end
                else
                    DebugLogs("Money Updated → OK (Hand: " .. Watchdog_State.Initial_Hand_Money .. "→" .. current_hand .. ", Bank: " .. Watchdog_State.Initial_Bank_Money .. "→" .. current_bank .. ")")
                    Watchdog_State.Initial_Hand_Money = current_hand
                    Watchdog_State.Initial_Bank_Money = current_bank
                end
            end, DebugLogs)
        end
    end)
end

Collection:InitializeWatchdog()
Collection:StartMoneyCheckLoop()

DebugLogs("Money Watchdog system started successfully")
