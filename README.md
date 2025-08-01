# New-UI-Library-I-found-is-pretty-not-good-I-feel-bad-and-he-pay-me-1-dollar-to-leak-this
So this Library is Called RushFxLib here's the tutorial





-- Load the RushFxLib UI Library
local RushFxLib = loadstring(game:HttpGet("https://pastefy.app/YlC9MU88/raw"))()

-- Create the main window
local Window = RushFxLib:CreateWindow({
    Title = "My Script Hub",              -- The title shown at the top
    Subtitle = "All features example",    -- Smaller subtitle below the title
    Transparent = false,                  -- Set to true for see-through GUI
    OpenName = "Open My UI"               -- Text on the "Open" button
})

-- Add a Tab (category of features)
local Tab = Window:AddTab("Main Features")

-- 1. Label (for displaying static text)
Tab:AddLabel("Welcome to the UI!")

-- 2. Paragraph (for longer text, titles + description)
Tab:AddParagraph("About", "This is a demo showing all UI features in RushFxLib.")

-- 3. Button (runs a function when clicked)
Tab:AddButton("Click Me", function()
    print("Button was clicked!")
end)

-- 4. Toggle (turn a feature on or off)
Tab:AddToggle("Auto-Farm", false, function(state)
    if state then
        print("Auto-Farm Enabled")
    else
        print("Auto-Farm Disabled")
    end
end)

-- 5. Slider (adjust a number value, such as WalkSpeed)
Tab:AddSlider("WalkSpeed", 10, 100, 16, function(value)
    local plr = game.Players.LocalPlayer
    if plr.Character and plr.Character:FindFirstChild("Humanoid") then
        plr.Character.Humanoid.WalkSpeed = value
    end
end)

-- 6. Textbox (user types input and presses enter or clicks away)
Tab:AddTextbox("Set JumpPower", "Enter jump power", function(text)
    local value = tonumber(text)
    local plr = game.Players.LocalPlayer
    if value and plr.Character and plr.Character:FindFirstChild("Humanoid") then
        plr.Character.Humanoid.JumpPower = value
    end
end)

-- 7. Add a second tab to organize features
local Tab2 = Window:AddTab("Other")

-- Example: Toggle gravity on/off
Tab2:AddToggle("Zero Gravity", false, function(state)
    if state then
        workspace.Gravity = 0
    else
        workspace.Gravity = 196.2
    end
end)

-- Example: Button to destroy the UI
Tab2:AddButton("Close UI", function()
    Window:Destroy()
end)

-- Example: Change title/subtitle dynamically
Tab2:AddButton("Rename UI", function()
    Window:ChangeTitle("New Title!")
    Window:ChangeSubtitle("Updated subtitle text")
end)
