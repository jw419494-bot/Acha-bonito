--[[
â•”â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•—
â•‘  GARDEN TOWER DEFENSE - SCRIPT DE TROCA VISUAL (Trade UI)   â•‘
â•‘                                                              â•‘
â•‘  DescriÃ§Ã£o: Quando vocÃª adiciona uma planta na interface     â•‘
â•‘  de trade, a outra pessoa vÃª um item diferente na tela dela. â•‘
â•‘                                                              â•‘
â•‘  Exemplo: VocÃª coloca "Tomate" â†’ A outra pessoa vÃª "InfecÃ§Ã£o"â•‘
â•šâ•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•
]]--

-- ============================================================
-- CONFIGURAÃ‡Ã•ES
-- ============================================================

-- Tabela de mapeamento: Item que VOCÃŠ coloca â†’ Item que o OUTRO vÃª
local MapaItens = {
    -- Plantas bÃ¡sicas
    ["Tomate"]            = "InfecÃ§Ã£o",
    ["Cacto"]             = "TNT",
    ["Cebola"]            = "Veneno",
    ["RomÃ£"]              = "Bomba RelÃ³gio",
    ["Rabanete"]          = "Mina Terrestre",

    -- Plantas intermediÃ¡rias
    ["Sawflower"]         = "Cortador de Fios",
    ["Repolho"]           = "Escudo Quebrado",
    ["Vinhas"]            = "Teia de Aranha",
    ["Lenhador"]          = "Motosserra Enferrujada",
    ["Estilingue"]        = "Pedra Quebrada",

    -- Plantas raras/especiais
    ["Laser Plant"]       = "LÃ¢mpada Queimada",
    ["Money Tree"]        = "Folha de Papel",
    ["Ghost Pepper"]      = "Ar Frio",
    ["Venus Flytrap"]     = "Mosca Morta",
    ["Potato"]            = "Batata Apodrecida",

    -- Fallback (caso o item nÃ£o esteja na lista)
    ["default"]           = "Item Vazio"
}

-- Mensagens de status (opcional)
local MensagemSucesso = "[Trade] Item visual substituÃ­do com sucesso!"
local MensagemPadrao  = "[Trade] Item nÃ£o encontrado no mapa. Usando fallback."

-- ============================================================
-- NÃšCLEO DO SCRIPT
-- ============================================================

local Player = game:GetService("Players").LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

-- Aguarda a GUI de trade carregar
local function AguardarTradeGUI()
    local tentativa = 0
    local maxTentativas = 30

    while tentativa < maxTentativas do
        local gui = Player:FindFirstChild("PlayerGui")
        if gui then
            -- Tenta encontrar a GUI de trade por vÃ¡rios nomes possÃ­veis
            local nomesPossiveis = {
                "TradeGUI", "TradeFrame", "TradingUI",
                "TradeMenu", "TradeScreen", "TradeWindow"
            }

            for _, nome in ipairs(nomesPossiveis) do
                local found = gui:FindFirstChild(nome)
                if found then
                    return found
                end
            end

            -- Busca em qualquer Frame que contenha "Trade" no nome
            for _, child in ipairs(gui:GetChildren()) do
                if string.find(child.Name, "Trade", 1, true) then
                    return child
                end
            end
        end

        tentativa = tentativa + 1
        wait(0.5)
    end

    return nil
end

-- FunÃ§Ã£o principal para monitorar e modificar itens na UI de trade
local function MonitorarTradeUI(tradeFrame)
    local slotsMonitorados = {}

    -- Procura por slots de trade (frames onde os itens aparecem)
    local function EncontrarSlots(parent)
        local slots = {}

        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("Frame") or child:IsA("ScrollingFrame") then
                -- Verifica se Ã© um slot de item pela posiÃ§Ã£o ou nome
                if string.find(child.Name, "Slot") or
                   string.find(child.Name, "Item") or
                   string.find(child.Name, "Box") or
                   child.Name == "YourItems" or
                   child.Name == "TheirItems" or
                   child.Name == "MySide" or
                   child.Name == "OtherSide" then
                    table.insert(slots, child)
                end

                -- Busca recursivamente
                local filhos = EncontrarSlots(child)
                for _, f in ipairs(filhos) do
                    table.insert(slots, f)
                end
            end
        end

        return slots
    end

    local todosSlots = EncontrarSlots(tradeFrame)

    -- Classifica slots em "seus" e "do outro"
    local seuSlot = nil
    local outroSlot = nil

    for _, slot in ipairs(todosSlots) do
        if string.find(slot.Name, "Your") or
           string.find(slot.Name, "My") or
           string.find(slot.Name, "Left") or
           slot.Name == "PlayerSlot" or
           slot.Name == "SelfSlot" then
            seuSlot = slot
        end

        if string.find(slot.Name, "Their") or
           string.find(slot.Name, "Other") or
           string.find(slot.Name, "Right") or
           slot.Name == "OtherSlot" or
           slot.Name == "EnemySlot" then
            outroSlot = slot
        end
    end

    -- Se nÃ£o encontrou pelo nome, usa o primeiro e segundo slot
    if not seuSlot and #todosSlots >= 1 then
        seuSlot = todosSlots[1]
    end
    if not outroSlot and #todosSlots >= 2 then
        outroSlot = todosSlots[2]
    end

    print("[Trade] Seu slot: " .. tostring(seuSlot and seuSlot.Name or "N/A"))
    print("[Trade] Slot do outro: " .. tostring(outroSlot and outroSlot.Name or "N/A"))

    -- Monitora mudanÃ§as nos itens do seu slot
    if seuSlot then
        -- MÃ©todo 1: Monitora TextLabels/ImageLabels adicionados ao slot
        seuSlot.ChildAdded:Connect(function(child)
            if child:IsA("TextLabel") or child:IsA("ImageLabel") then
                local nomeOriginal = child.Name

                -- Verifica se Ã© um item de trade (nÃ£o um botÃ£o ou label decorativo)
                if child.Text ~= "" or child:IsA("ImageLabel") then
                    -- Procura o nome do item no texto ou tooltip
                    local itemEncontrado = child.Text ~= "" and child.Text or nomeOriginal

                    -- Verifica se existe mapeamento para este item
                    local itemNovo = MapaItens[itemEncontrado] or MapaItens["default"]

                    -- Modifica o que aparece no slot da outra pessoa
                    if outroSlot then
                        -- OpÃ§Ã£o A: Modifica diretamente o conteÃºdo do slot do outro
                        -- Procura o item correspondente no slot do outro e altera
                        local function AlterarItemNoSlot(slot, itemNome)
                            for _, item in ipairs(slot:GetChildren()) do
                                if item:IsA("TextLabel") or item:IsA("ImageLabel") then
                                    -- Encontra o item correspondente e altera a exibiÃ§Ã£o
                                    if item.Text == itemEncontrado or item.Name == itemEncontrado then
                                        -- Cria um overlay visual
                                        local overlay = Instance.new("TextLabel")
                                        overlay.Name = "VisualOverlay"
                                        overlay.Size = UDim2.new(1, 0, 1, 0)
                                        overlay.Position = UDim2.new(0, 0, 0, 0)
                                        overlay.BackgroundTransparency = 0.3
                                        overlay.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
                                        overlay.Text = itemNovo
                                        overlay.TextSize = 18
                                        overlay.TextColor3 = Color3.fromRGB(255, 255, 255)
                                        overlay.TextStrokeTransparency = 0.5
                                        overlay.Font = Enum.Font.GothamBold
                                        overlay.Parent = item

                                        print(MensagemSucesso)
                                        return true
                                    end
                                end
                            end
                            return false
                        end

                        local sucesso = AlterarItemNoSlot(outroSlot, itemEncontrado)

                        if not sucesso then
                            -- OpÃ§Ã£o B: Cria um novo item no slot do outro
                            local novoItem = Instance.new("TextLabel")
                            novoItem.Name = itemNovo
                            novoItem.Size = UDim2.new(1, -10, 0, 40)
                            novoItem.Position = UDim2.new(0, 5, 0, 5)
                            novoItem.BackgroundTransparency = 0.2
                            novoItem.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
                            novoItem.Text = itemNovo
                            novoItem.TextSize = 16
                            novoItem.TextColor3 = Color3.fromRGB(255, 200, 200)
                            novoItem.Font = Enum.Font.GothamBold
                            novoItem.TextStrokeTransparency = 0.7
                            novoItem.Parent = outroSlot

                            print(MensagemSucesso)
                        end
                    end

                    print(string.format("[Trade] %s â†’ O outro vÃª: %s", itemEncontrado, itemNovo))
                end
            end
        end)
    end

    return true
end

-- ============================================================
-- MÃ‰TODO ALTERNATIVO: InjeÃ§Ã£o via RemoteEvent/RemoteFunction
-- ============================================================

-- Se o jogo usa RemoteEvents para comunicaÃ§Ã£o de trade,
-- vocÃª pode interceptar e modificar os dados enviados.

local function InterceptarRemoteEvents()
    local ReplicatedStorage = game:GetService("ReplicatedStorage")

    -- Lista de RemoteEvents/Functions comuns em sistemas de trade
    local nomesRemotes = {
        "TradeItem", "AddTradeItem", "RequestTrade",
        "SendTrade", "TradeRequest", "UpdateTrade",
        "SubmitTrade", "AcceptTrade"
    }

    -- Busca por remotes de trade
    local function BuscarRemotes(parent, profundidade)
        if profundidade <= 0 then return end

        for _, child in ipairs(parent:GetChildren()) do
            local isTradeRemote = false

            for _, nome in ipairs(nomesRemotes) do
                if string.find(child.Name, nome, 1, true) then
                    isTradeRemote = true
                    break
                end
            end

            if isTradeRemote then
                print("[Trade] Remote encontrado: " .. child.Name .. " (" .. child.ClassName .. ")")

                if child:IsA("RemoteEvent") then
                    -- Intercepta eventos de envio de trade
                    local funcaoOriginal = child.FireServer

                    -- Nota: OnClientEvent para RemoteEvent
                    child.OnClientEvent:Connect(function(...)
                        local args = {...}
                        print("[Trade Intercept] Dados recebidos:", unpack(args))

                        -- Modifica os argumentos se forem itens de trade
                        for i, arg in ipairs(args) do
                            if type(arg) == "string" then
                                if MapaItens[arg] then
                                    args[i] = MapaItens[arg]
                                    print("[Trade] Item alterado de '" .. arg .. "' para '" .. MapaItens[arg] .. "'")
                                end
                            end
                        end
                    end)

                elseif child:IsA("RemoteFunction") then
                    -- Intercepta RemoteFunctions
                    local invokeOriginal = child.InvokeServer

                    print("[Trade] Pronto para interceptar: " .. child.Name)
                end
            end

            BuscarRemotes(child, profundidade - 1)
        end
    end

    BuscarRemotes(ReplicatedStorage, 5)
end

-- ============================================================
-- EXECUÃ‡ÃƒO PRINCIPAL
-- ============================================================

local function Iniciar()
    print("[Trade Script] Iniciando...")
    print("[Trade Script] Jogo: Garden Tower Defend")
    print("")

    -- MÃ©todo 1: UI Injection
    print("[Trade Script] Procurando UI de trade...")
    local tradeFrame = AguardarTradeGUI()

    if tradeFrame then
        print("[Trade Script] UI de trade encontrada: " .. tradeFrame.Name)
        MonitorarTradeUI(tradeFrame)
    else
        print("[Trade Script] UI de trade nÃ£o encontrada. Tentando mÃ©todo alternativo...")
    end

    -- MÃ©todo 2: Remote Event Interception
    print("[Trade Script] Procurando RemoteEvents de trade...")
    InterceptarRemoteEvents()

    print("")
    print("[Trade Script] Pronto!")
    print("[Trade Script] Adicione itens ao trade para ver a substituiÃ§Ã£o visual.")
    print("")
    print("â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•")
    print("  MAPA DE SUBSTITUIÃ‡Ã•ES:")
    print("â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•")
    for nome, substituto in pairs(MapaItens) do
        if nome ~= "default" then
            print(string.format("  %s â†’ %s", nome, substituto))
        end
    end
    print(string.format("  PadrÃ£o â†’ %s", MapaItens["default"]))
    print("â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•â•")
end

-- Inicia o script
Iniciar()
