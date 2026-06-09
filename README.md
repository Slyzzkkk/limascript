-- ========================================================
-- LIMA SCRIPT - AUTO ROUTE PRETO E BRANCO
-- ========================================================

local LIMA_ENV = type(getgenv) == "function" and getgenv() or _G

if type(LIMA_ENV.LIMA_SCRIPT_UNLOAD) == "function" then
	pcall(LIMA_ENV.LIMA_SCRIPT_UNLOAD)
end

LIMA_ENV.LIMA_SCRIPT_UNLOAD = nil

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local conexoesPersistentes = {}

local function conectarPersistente(sinal, callback)
	local conexao = sinal:Connect(callback)
	table.insert(conexoesPersistentes, conexao)
	return conexao
end

-- ========================================================
-- CONFIGURACOES
-- ========================================================

local TEMPORIZACAO = {
	verificacao = 0.05,
	estabilizacaoInicio = 0.75,
	limitePreparacao = 6,
	margemTween = 1,
	recuperacao = 0.5,
	reinicioManual = 0.15,
	trocaFase = 0.15,
	fixacaoManual = 2,
	limiteRetornoInicio = 4,
	raioConfirmacaoInicio = 35,
	confirmacaoRetornoInicio = 0.25,
	monitorInterface = 0.5,
	debounceComando = 0.2
}

local velocidade = 500
local alturaExtra = 5
local intervaloEntreLoops = 2
local pausaEntrePontos = 0.08
local tempoContatoWin = 0.08

local godModeAtivo = false
local autoWinAtivo = false
local seMovendo = false
local geracaoAutoWin = 0
local faseSelecionada = "Fase 1"
local tweenAutoWinAtual
local geracaoTweenAutoWin = 0
local tarefaAutoWinExecutando = false
local ultimoComandoAutoWin = 0
local ultimoComandoFase = 0
local ultimoComandoManual = 0
local ultimoComandoAjuste = 0
local reiniciarAoAlterarAjuste = true
local estadoAutoWin = "PARADO"

local cicloAtual = 0
local pontoAtual = 0
local totalPontos = 0
local statusAtual = "Pronto para iniciar"

-- Cada fase possui um trecho normal e dois blocos de vitoria separados.
-- Ao selecionar uma fase, o circuito junta todos os trechos desde a Fase 1,
-- ignora as vitorias anteriores e toca somente a vitoria escolhida.
local pontosIniciais = {
	CFrame.new(
		-397.516235,
		502.457092,
		-176.721313,
		-1.1920929e-07,
		0,
		-1.00000012,
		0,
		1,
		0,
		1.00000012,
		0,
		-1.1920929e-07
	),
	CFrame.new(
		-397.516235,
		503,
		-176.721329,
		-1,
		0,
		0,
		0,
		1,
		0,
		0,
		0,
		-1
	)
}

local trechosPorFase = {
	[1] = {
		CFrame.new(-394.37326, 501.594543, -3.7219429),
		CFrame.new(-400.682556, 500.19455, 64.5167084),
		CFrame.new(-404.310455, 501.594421, 134.689438)
	},
	[2] = {
		CFrame.new(-398.050781, 496.406097, 263.632996),
		CFrame.new(-395.322449, 497.806091, 396.832977)
	},
	[3] = {
		CFrame.new(-357.086029, 497.976562, 467.626282),
		CFrame.new(-346.159576, 524.973511, 576.023621),
		CFrame.new(-455.783356, 524.951965, 564.65094),
		CFrame.new(-450.332275, 551.95343, 467.412659),
		CFrame.new(-346.191101, 551.858215, 473.148376),
		CFrame.new(-359.887299, 578.8797, 579.321777),
		CFrame.new(-453.388763, 578.856689, 573.399597),
		CFrame.new(-398.572449, 606.11322, 570.34613)
	},
	[4] = {
		CFrame.new(-380.528046, 605.531189, 717.15448),
		CFrame.new(-402.210449, 605.593689, 827.703186)
	},
	[5] = {
		CFrame.new(-406.884399, 605.331787, 958.373901),
		CFrame.new(-398.630951, 605.331787, 1164.18738)
	},
	[6] = {
		CFrame.new(-403.356232, 605.161804, 1440.10876),
		CFrame.new(-362.490997, 626.099121, 1594.06726),
		CFrame.new(-362.484558, 604.161011, 1759.84875),
		CFrame.new(-400.453522, 605.327393, 1918.68396),
		CFrame.new(-403.181915, 616.246338, 2136.55176),
		CFrame.new(-403.181915, 611.888672, 2300.35303)
	},
	[7] = {
		CFrame.new(-400.417053, 621.226562, 2512.09985),
		CFrame.new(-400.417053, 621.226562, 2591.27661)
	},
	[8] = {
		CFrame.new(-398.542633, 621.230896, 2744.43213),
		CFrame.new(-403.988983, 621.230896, 2857.87085),
		CFrame.new(-401.271027, 621.230896, 2974.36133),
		CFrame.new(-401.271027, 621.230896, 3127.66113)
	},
	[9] = {
		CFrame.new(-402.541931, 620.83252, 3276.24316),
		CFrame.new(-329.89328, 620.83252, 3356.54004),
		CFrame.new(-324.792816, 620.83252, 3586.84009),
		CFrame.new(-137.625122, 620.83252, 3833.09326)
	},
	[10] = {
		CFrame.new(-20.1941528, 622.191895, 3866.11572),
		CFrame.new(504.878967, 622.185547, 3866.32275),
		CFrame.new(952.463684, 622.179993, 3860.97192)
	},
	[11] = {
		CFrame.new(1323.40149, 603.29364, 3863.37769),
		CFrame.new(1761.53882, 612.29364, 3951.39844),
		CFrame.new(2105.49194, 612.79364, 3968.45361)
	},
	[12] = {
		CFrame.new(2456.60278, 626.207703, 3876.6333),
		CFrame.new(2684.47949, 632.437683, 3871.19629),
		CFrame.new(2742.58447, 573.32489, 3871.19629),
		CFrame.new(2980.45752, 574.224854, 3873.88965),
		CFrame.new(3192.1394, 582.663147, 3871.16113)
	}
}

local vitoriasPorFase = {
	[1] = {
		CFrame.new(-413.971985, 498.170471, 189.874847),
		CFrame.new(-413.972107, 497.670685, 189.874786)
	},
	[2] = {
		CFrame.new(-414.599762, 498.170471, 433.411469),
		CFrame.new(-414.599915, 497.670746, 433.411774)
	},
	[3] = {
		CFrame.new(-417.131653, 605.895508, 606.915039),
		CFrame.new(-417.131714, 605.395752, 606.914856)
	},
	[4] = {
		CFrame.new(-418.131653, 605.458008, 841.595093),
		CFrame.new(-418.131714, 604.958252, 841.59491)
	},
	[5] = {
		CFrame.new(-417.271027, 605.456604, 1261.27368),
		CFrame.new(-417.271088, 604.956848, 1261.27344)
	},
	[6] = {
		CFrame.new(-417.271027, 621.228455, 2415.65137),
		CFrame.new(-417.271088, 620.728699, 2415.65137)
	},
	[7] = {
		CFrame.new(-417.271027, 621.413269, 2650.78271),
		CFrame.new(-417.271088, 620.913513, 2650.78271)
	},
	[8] = {
		CFrame.new(-417.271027, 621.228455, 3158.65137),
		CFrame.new(-417.271088, 620.728699, 3158.65625)
	},
	[9] = {
		CFrame.new(-59.9252052, 621.228455, 3883.21021),
		CFrame.new(-59.9252663, 620.728699, 3883.21509)
	},
	[10] = {
		CFrame.new(1228.42297, 621.591309, 3908.9353),
		CFrame.new(1228.42297, 621.091553, 3908.94019)
	},
	[11] = {
		CFrame.new(2400.20679, 625.536072, 3887.9353),
		CFrame.new(2400.20679, 625.036316, 3887.94019)
	},
	[12] = {
		CFrame.new(3269.20679, 590.632568, 3887.9353),
		CFrame.new(3269.20679, 590.132812, 3887.94019)
	}
}

local bancoDeFases = {}

local function reconstruirBancoDeFases()
	local circuitoAcumulado = {}
	local faseDeCadaPonto = {}

	for _, pontoInicial in ipairs(pontosIniciais) do
		table.insert(circuitoAcumulado, pontoInicial)
		table.insert(faseDeCadaPonto, 1)
	end

	for numeroFase = 1, 12 do
		for _, ponto in ipairs(trechosPorFase[numeroFase] or {}) do
			table.insert(circuitoAcumulado, ponto)
			table.insert(faseDeCadaPonto, numeroFase)
		end

		local circuitoDaFase = {}
		for _, ponto in ipairs(circuitoAcumulado) do
			table.insert(circuitoDaFase, ponto)
		end

		local fasesDoCircuito = {}
		for _, faseDoPonto in ipairs(faseDeCadaPonto) do
			table.insert(fasesDoCircuito, faseDoPonto)
		end

		bancoDeFases["Fase " .. numeroFase] = {
			numero = numeroFase,
			circuito = circuitoDaFase,
			fasesDoCircuito = fasesDoCircuito,
			vitorias = vitoriasPorFase[numeroFase]
		}
	end
end

reconstruirBancoDeFases()

local atualizarInterface = function() end

local function definirStatus(texto)
	if statusAtual == texto then return end
	statusAtual = texto
	atualizarInterface()
end

local function definirEstadoAutoWin(estado, texto)
	estadoAutoWin = estado
	if texto then
		definirStatus(texto)
	end
end

local function nomesDasFases()
	local nomes = {}

	for nome in pairs(bancoDeFases) do
		table.insert(nomes, nome)
	end

	table.sort(nomes, function(a, b)
		local numeroA = tonumber(string.match(a, "%d+")) or math.huge
		local numeroB = tonumber(string.match(b, "%d+")) or math.huge

		if numeroA == numeroB then
			return a < b
		end

		return numeroA < numeroB
	end)

	return nomes
end

local function rotaValida(nomeFase)
	local rota = bancoDeFases[nomeFase]
	return rota ~= nil
		and #rota.circuito >= 1
		and rota.vitorias ~= nil
		and #rota.vitorias == 2
end

-- ========================================================
-- GOD MODE
-- ========================================================

local conexaoVida
local conexaoFisica
local conexaoEstado
local conexaoDescendente
local personagemDefendido
local humanoidDefendido
local breakJointsOriginal
local requiresNeckOriginal

local function desconectarDefesas()
	if conexaoVida then
		conexaoVida:Disconnect()
		conexaoVida = nil
	end

	if conexaoFisica then
		conexaoFisica:Disconnect()
		conexaoFisica = nil
	end

	if conexaoEstado then
		conexaoEstado:Disconnect()
		conexaoEstado = nil
	end

	if conexaoDescendente then
		conexaoDescendente:Disconnect()
		conexaoDescendente = nil
	end

	if humanoidDefendido and humanoidDefendido.Parent then
		pcall(function()
			humanoidDefendido.BreakJointsOnDeath = breakJointsOriginal
			humanoidDefendido.RequiresNeck = requiresNeckOriginal
		end)
	end

	personagemDefendido = nil
	humanoidDefendido = nil
	breakJointsOriginal = nil
	requiresNeckOriginal = nil
end

local function definirToque(character, ativo)
	if not character then return end

	for _, parte in ipairs(character:GetDescendants()) do
		if parte:IsA("BasePart") then
			parte.CanTouch = ativo
		end
	end
end

local function restaurarToque(character)
	definirToque(character, true)
end

local function removerDefesas()
	desconectarDefesas()
	restaurarToque(player.Character)
end

local function aplicarDefesas()
	if not godModeAtivo then
		removerDefesas()
		return
	end

	local character = player.Character
	if not character then return end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local rootPart = character:FindFirstChild("HumanoidRootPart")
	if not humanoid or not rootPart then return end

	if personagemDefendido ~= character
		or not conexaoVida
		or not conexaoVida.Connected
		or not conexaoFisica
		or not conexaoFisica.Connected
		or not conexaoEstado
		or not conexaoEstado.Connected
		or not conexaoDescendente
		or not conexaoDescendente.Connected then
		desconectarDefesas()
		personagemDefendido = character
		humanoidDefendido = humanoid
		breakJointsOriginal = humanoid.BreakJointsOnDeath
		requiresNeckOriginal = humanoid.RequiresNeck

		humanoid.BreakJointsOnDeath = false
		humanoid.RequiresNeck = false

		conexaoVida = humanoid.HealthChanged:Connect(function(vidaAtual)
			if not godModeAtivo or personagemDefendido ~= character then
				desconectarDefesas()
				return
			end

			if vidaAtual < humanoid.MaxHealth then
				humanoid.Health = humanoid.MaxHealth
			end
		end)

		conexaoEstado = humanoid.StateChanged:Connect(function(_, novoEstado)
			if not godModeAtivo or personagemDefendido ~= character then
				return
			end

			if novoEstado == Enum.HumanoidStateType.Dead then
				humanoid.Health = humanoid.MaxHealth
				humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
			end
		end)

		conexaoDescendente = character.DescendantAdded:Connect(function(descendente)
			if godModeAtivo
				and personagemDefendido == character
				and descendente:IsA("BasePart") then
				descendente.CanTouch = false
			end
		end)

		conexaoFisica = RunService.Heartbeat:Connect(function()
			if not godModeAtivo
				or personagemDefendido ~= character
				or not character.Parent
				or not rootPart.Parent then
				desconectarDefesas()
				return
			end

			if humanoid.Health < humanoid.MaxHealth then
				humanoid.Health = humanoid.MaxHealth
			end

			if humanoid.MoveDirection.Magnitude == 0 then
				rootPart.AssemblyLinearVelocity = Vector3.new(0, rootPart.AssemblyLinearVelocity.Y, 0)
				rootPart.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
			end
		end)
	end

	humanoid.Health = humanoid.MaxHealth
	definirToque(character, false)
end

conectarPersistente(player.CharacterAdded, function(character)
	if godModeAtivo then
		task.wait(TEMPORIZACAO.recuperacao)
		aplicarDefesas()
	end
end)

-- ========================================================
-- MOTOR DO LOOP
-- ========================================================

local function autoWinValido(geracao)
	return autoWinAtivo and geracao == geracaoAutoWin
end

local function obterRootPartSemLoop()
	local character = player.Character or player.CharacterAdded:Wait()
	return character:WaitForChild("HumanoidRootPart", 5)
end

local iniciarLoop

local function montarRotaCompleta(rota)
	local cframes = {}

	for _, ponto in ipairs(rota.circuito) do
		table.insert(cframes, ponto)
	end

	for _, ponto in ipairs(rota.vitorias) do
		table.insert(cframes, ponto)
	end

	return cframes
end

local function cancelarTweenAutoWin(geracaoEsperada)
	if geracaoEsperada
		and geracaoTweenAutoWin ~= 0
		and geracaoTweenAutoWin ~= geracaoEsperada then
		return
	end

	local tween = tweenAutoWinAtual
	tweenAutoWinAtual = nil
	geracaoTweenAutoWin = 0

	if tween then
		pcall(function()
			tween:Cancel()
		end)
	end
end

local function esperarCiclo(segundos, geracao)
	local fimDaEspera = os.clock() + math.max(segundos, 0)

	while autoWinValido(geracao) and os.clock() < fimDaEspera do
		task.wait(math.min(
			TEMPORIZACAO.verificacao,
			math.max(0, fimDaEspera - os.clock())
		))
	end

	return autoWinValido(geracao)
end

local function montarPontosDeInicioComAltura()
	local pontos = {}

	for _, cframeInicial in ipairs(pontosIniciais) do
		table.insert(
			pontos,
			cframeInicial + Vector3.new(0, alturaExtra, 0)
		)
	end

	return pontos
end

local function distanciaAteInicioMaisProximo(posicao, pontosDeInicio)
	local menorDistancia = math.huge

	for _, pontoInicial in ipairs(pontosDeInicio) do
		menorDistancia = math.min(
			menorDistancia,
			(posicao - pontoInicial.Position).Magnitude
		)
	end

	return menorDistancia
end

local function aguardarRetornoAoInicio(geracao, pontosDeInicio)
	definirEstadoAutoWin(
		"RETORNANDO",
		"Aguardando o servidor devolver ao inicio"
	)

	local limite = os.clock() + TEMPORIZACAO.limiteRetornoInicio
	local inicioConfirmadoDesde

	while autoWinValido(geracao) and os.clock() < limite do
		local characterAtual = player.Character
		local rootAtual = characterAtual
			and characterAtual:FindFirstChild("HumanoidRootPart")

		if rootAtual and rootAtual.Parent then
			local distanciaInicio = distanciaAteInicioMaisProximo(
				rootAtual.Position,
				pontosDeInicio
			)

			if distanciaInicio <= TEMPORIZACAO.raioConfirmacaoInicio then
				rootAtual.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
				rootAtual.AssemblyAngularVelocity = Vector3.new(0, 0, 0)

				inicioConfirmadoDesde = inicioConfirmadoDesde or os.clock()
				if os.clock() - inicioConfirmadoDesde
					>= TEMPORIZACAO.confirmacaoRetornoInicio then
					return true
				end
			else
				inicioConfirmadoDesde = nil
			end
		else
			inicioConfirmadoDesde = nil
		end

		task.wait(TEMPORIZACAO.verificacao)
	end

	if not autoWinValido(geracao) then
		return false
	end

	local characterAtual = player.Character
	local rootAtual = characterAtual
		and characterAtual:FindFirstChild("HumanoidRootPart")

	if not rootAtual then
		return false
	end

	-- Fallback: se o servidor nao devolver dentro do limite, posiciona
	-- uma unica vez no inicio e so depois libera a espera de 2 segundos.
	rootAtual.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
	rootAtual.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
	rootAtual.CFrame = pontosDeInicio[1]
	return esperarCiclo(TEMPORIZACAO.trocaFase, geracao)
end

local function aguardarTempoCompletoNoInicio(
	geracao,
	pontosDeInicio,
	segundos
)
	local inicioDaContagem
	local ultimoSegundoExibido

	while autoWinValido(geracao) do
		local characterAtual = player.Character
		local rootAtual = characterAtual
			and characterAtual:FindFirstChild("HumanoidRootPart")
		local estaNoInicio = false

		if rootAtual and rootAtual.Parent then
			estaNoInicio = distanciaAteInicioMaisProximo(
				rootAtual.Position,
				pontosDeInicio
			) <= TEMPORIZACAO.raioConfirmacaoInicio
		end

		if estaNoInicio then
			inicioDaContagem = inicioDaContagem or os.clock()
			local decorrido = os.clock() - inicioDaContagem
			local restante = math.max(0, segundos - decorrido)
			local segundoExibido = math.ceil(restante)

			if segundoExibido ~= ultimoSegundoExibido then
				ultimoSegundoExibido = segundoExibido
				definirEstadoAutoWin(
					"AGUARDANDO",
					"Novo ciclo em " .. segundoExibido .. "s"
				)
			end

			if decorrido >= segundos then
				return true
			end
		else
			inicioDaContagem = nil
			ultimoSegundoExibido = nil
			definirEstadoAutoWin(
				"RETORNANDO",
				"Retorno instavel. Aguardando o inicio"
			)
		end

		task.wait(TEMPORIZACAO.verificacao)
	end

	return false
end

local function moverPontoSequencial(rootPart, destino, geracao)
	if not autoWinValido(geracao)
		or not rootPart.Parent then
		return false
	end

	local distancia = (rootPart.Position - destino.Position).Magnitude
	if distancia <= 1.5 then
		rootPart.CFrame = destino
		return true
	end

	cancelarTweenAutoWin(geracao)

	if not autoWinValido(geracao)
		or not rootPart.Parent then
		return false
	end

	local tempoDeVoo = distancia / math.max(velocidade, 1)
	local tween = TweenService:Create(
		rootPart,
		TweenInfo.new(
			tempoDeVoo,
			Enum.EasingStyle.Linear,
			Enum.EasingDirection.Out
		),
		{ CFrame = destino }
	)

	tweenAutoWinAtual = tween
	geracaoTweenAutoWin = geracao
	tween:Play()
	local estado = tween.Completed:Wait()

	if tweenAutoWinAtual == tween then
		tweenAutoWinAtual = nil
		geracaoTweenAutoWin = 0
	end

	return estado == Enum.PlaybackState.Completed
		and autoWinValido(geracao)
		and rootPart.Parent ~= nil
end

local function executarAutoWin(geracao, nomeFase, rota)
	local cframesDaFase = montarRotaCompleta(rota)
	totalPontos = #cframesDaFase

	while autoWinValido(geracao) do
		cancelarTweenAutoWin(geracao)

		local character = player.Character
		local rootPart = character
			and character:FindFirstChild("HumanoidRootPart")
		local percursoCompleto = false
		local pontosDeInicio = montarPontosDeInicioComAltura()
		local pontoInicial = pontosDeInicio[1]

		if rootPart and #cframesDaFase >= 3 then
			cicloAtual = cicloAtual + 1
			pontoAtual = 0
			rootPart.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
			rootPart.AssemblyAngularVelocity = Vector3.new(0, 0, 0)

			if godModeAtivo then
				aplicarDefesas()
			end

			rootPart.CFrame = pontoInicial

			definirEstadoAutoWin(
				"PERCORRENDO",
				"Ciclo " .. cicloAtual .. ": iniciando pela Fase 1"
			)

			if not esperarCiclo(0.2, geracao) then
				break
			end

			local indiceEsperado = 1
			percursoCompleto = true

			for indice = 1, #cframesDaFase do
				if indice == #cframesDaFase
					and pontoAtual == indice - 1
					and (
						not rootPart.Parent
						or player.Character ~= character
					) then
					pontoAtual = #cframesDaFase
					indiceEsperado = #cframesDaFase + 1
					definirEstadoAutoWin(
						"AGUARDANDO",
						"Vitoria registrada pelo servidor"
					)
					break
				end

				if indice ~= indiceEsperado
					or not autoWinValido(geracao)
					or not rootPart.Parent then
					percursoCompleto = false
					break
				end

				seMovendo = true

				local destinoOriginal = cframesDaFase[indice]
				local ehPontoDeVitoria = indice >= #cframesDaFase - 1
				local destino

				if ehPontoDeVitoria
					and indice == #cframesDaFase
					and pontoAtual == indice - 1 then
					local distanciaDoTrofeuAnterior = (
						rootPart.Position
						- cframesDaFase[indice - 1].Position
					).Magnitude
					local distanciaDoInicio = (
						distanciaAteInicioMaisProximo(
							rootPart.Position,
							pontosDeInicio
						)
					)

					-- O servidor ja registrou o primeiro trofeu e devolveu
					-- o personagem ao inicio. Nao cria um tween de volta.
					if distanciaDoTrofeuAnterior > 25
						and distanciaDoInicio < 100 then
						pontoAtual = #cframesDaFase
						indiceEsperado = #cframesDaFase + 1
						definirEstadoAutoWin(
							"AGUARDANDO",
							"Vitoria registrada. Permanecendo no inicio"
						)
						break
					end
				end

				if ehPontoDeVitoria then
					destino = destinoOriginal
					removerDefesas()
					definirEstadoAutoWin(
						"VITORIA",
						nomeFase
							.. ": coletando vitoria "
							.. (indice - (#cframesDaFase - 2))
							.. "/2"
					)
				else
					destino = destinoOriginal
						+ Vector3.new(0, alturaExtra, 0)

					if godModeAtivo then
						aplicarDefesas()
					end

					definirEstadoAutoWin(
						"PERCORRENDO",
						nomeFase
							.. ": ponto "
							.. indice
							.. "/"
							.. (#cframesDaFase - 2)
					)
				end

				if ehPontoDeVitoria
					and indice == #cframesDaFase
					and pontoAtual == indice - 1
					and (
						rootPart.Position - destino.Position
					).Magnitude > 25 then
					pontoAtual = #cframesDaFase
					indiceEsperado = #cframesDaFase + 1
					definirEstadoAutoWin(
						"AGUARDANDO",
						"Vitoria confirmada. Segundo trofeu cancelado"
					)
					break
				end

				if not moverPontoSequencial(
					rootPart,
					destino,
					geracao
				) then
					percursoCompleto = false
					break
				end

				pontoAtual = indice
				indiceEsperado = indice + 1

				local tempoDoPonto

				if ehPontoDeVitoria then
					tempoDoPonto = indice == #cframesDaFase
						and tempoContatoWin
						or 0
				else
					tempoDoPonto = pausaEntrePontos
				end

				if not esperarCiclo(tempoDoPonto, geracao) then
					percursoCompleto = false
					break
				end

				seMovendo = false
			end

			cancelarTweenAutoWin(geracao)
			seMovendo = false
			percursoCompleto = percursoCompleto
				and pontoAtual == #cframesDaFase

			if rootPart.Parent then
				rootPart.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
				rootPart.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
			end

			if godModeAtivo then
				aplicarDefesas()
			end

			if percursoCompleto then
				definirEstadoAutoWin(
					"AGUARDANDO",
					"Vitoria concluida. Aguardando novo ciclo"
				)
			else
				definirEstadoAutoWin(
					"RECUPERANDO",
					"Percurso interrompido. Voltando ao inicio"
				)
			end
		else
			definirEstadoAutoWin(
				"RECUPERANDO",
				"Personagem indisponivel. Tentando novamente"
			)
		end

		if autoWinValido(geracao) and percursoCompleto then
			if not aguardarRetornoAoInicio(
				geracao,
				pontosDeInicio
			) then
				break
			end

			if not aguardarTempoCompletoNoInicio(
				geracao,
				pontosDeInicio,
				intervaloEntreLoops
			) then
				break
			end
		elseif autoWinValido(geracao) then
			if not esperarCiclo(TEMPORIZACAO.recuperacao, geracao) then
				break
			end
		else
			break
		end
	end

	cancelarTweenAutoWin(geracao)
	seMovendo = false

	if geracao == geracaoAutoWin and not autoWinAtivo then
		definirEstadoAutoWin("PARADO", "Loop parado")
	end
end

local function pararLoop(mensagem)
	cancelarTweenAutoWin()
	autoWinAtivo = false
	geracaoAutoWin = geracaoAutoWin + 1
	seMovendo = false
	pontoAtual = 0
	tarefaAutoWinExecutando = false

	if godModeAtivo then
		aplicarDefesas()
	else
		restaurarToque(player.Character)
	end

	definirEstadoAutoWin("PARADO", mensagem or "Loop parado")
end

iniciarLoop = function()
	local rota = bancoDeFases[faseSelecionada]

	if autoWinAtivo and tarefaAutoWinExecutando then
		definirStatus("O loop ja esta em execucao")
		return false
	end

	if not rotaValida(faseSelecionada) then
		pararLoop("Rota incompleta")
		warn(faseSelecionada .. " esta incompleta.")
		return false
	end

	cancelarTweenAutoWin()
	geracaoAutoWin = geracaoAutoWin + 1
	autoWinAtivo = true
	seMovendo = false
	cicloAtual = 0

	local geracao = geracaoAutoWin
	definirEstadoAutoWin(
		"INICIANDO",
		"Iniciando na Fase 1 para concluir " .. faseSelecionada
	)
	tarefaAutoWinExecutando = true
	local nomeFase = faseSelecionada

	task.spawn(function()
		local ok, erro = xpcall(function()
			executarAutoWin(geracao, nomeFase, rota)
		end, function(mensagem)
			return tostring(mensagem)
		end)

		if geracao == geracaoAutoWin then
			tarefaAutoWinExecutando = false
		end

		if not ok and geracao == geracaoAutoWin then
			cancelarTweenAutoWin(geracao)
			autoWinAtivo = false
			seMovendo = false
			restaurarToque(player.Character)
			definirEstadoAutoWin("ERRO", "Erro tratado. Loop interrompido")
			warn("LIMA SCRIPT Auto Win: " .. erro)
		end
	end)
	return true
end

local function reiniciarLoop()
	local estavaAtivo = autoWinAtivo
	pararLoop("Reiniciando a rota")
	local geracaoDoComando = geracaoAutoWin

	task.delay(TEMPORIZACAO.reinicioManual, function()
		if geracaoAutoWin ~= geracaoDoComando or autoWinAtivo then
			return
		end

		if estavaAtivo then
			iniciarLoop()
		else
			local rota = bancoDeFases[faseSelecionada]
			if not rotaValida(faseSelecionada) then
				definirStatus("Nao e possivel reiniciar uma rota incompleta")
				return
			end

			local rootPart = obterRootPartSemLoop()
			if not rootPart then
				definirStatus("Personagem indisponivel")
				return
			end

			local pontoInicial = rota.circuito[1]
			local fimDaFixacao = os.clock() + TEMPORIZACAO.fixacaoManual

			while os.clock() < fimDaFixacao do
				rootPart = obterRootPartSemLoop()
				if not rootPart then break end

				definirToque(rootPart.Parent, false)
				rootPart.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
				rootPart.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
				rootPart.CFrame = pontoInicial
					+ Vector3.new(0, math.max(alturaExtra, 2), 0)
				task.wait(TEMPORIZACAO.verificacao)
			end

			if godModeAtivo then
				aplicarDefesas()
			else
				restaurarToque(player.Character)
			end

			definirStatus("Posicionado no inicio da Fase 1")
		end
	end)
end

local function usarPosicaoAtualComoInicio()
	local rootPart = obterRootPartSemLoop()
	if not rootPart then
		definirStatus("Personagem indisponivel")
		return
	end

	local estavaAtivo = autoWinAtivo
	if estavaAtivo then
		pararLoop("Atualizando o inicio global")
	end

	local deslocamentoSegundoPonto = pontosIniciais[1]:ToObjectSpace(
		pontosIniciais[2]
	)
	pontosIniciais[1] = rootPart.CFrame
	pontosIniciais[2] = rootPart.CFrame * deslocamentoSegundoPonto
	reconstruirBancoDeFases()

	local rota = bancoDeFases[faseSelecionada]
	totalPontos = #rota.circuito + #rota.vitorias
	definirStatus("Par de pontos iniciais atualizado")

	if estavaAtivo then
		local geracaoDoComando = geracaoAutoWin
		task.delay(TEMPORIZACAO.reinicioManual, function()
			if geracaoAutoWin == geracaoDoComando
				and not autoWinAtivo then
				iniciarLoop()
			end
		end)
	end
end

-- ========================================================
-- SISTEMA DE LICENCA
-- ========================================================

local KEY_CONFIG = {
	apiUrl = LIMA_ENV.LIMA_KEY_API_URL
		or "https://6a287d1988ed996d245e73a8--radiant-marigold-fc1200.netlify.app/api/v1/keys/validate",
	siteUrl = LIMA_ENV.LIMA_KEY_SITE_URL
		or "https://6a287d1988ed996d245e73a8--radiant-marigold-fc1200.netlify.app",
	product = "lima-script",
	saveFile = "LIMA_SCRIPT_KEY.txt"
}

local function requisicaoKey(opcoes)
	local requestFn = rawget(LIMA_ENV, "request")
		or rawget(LIMA_ENV, "http_request")
		or rawget(_G, "request")
		or rawget(_G, "http_request")
		or (type(request) == "function" and request)
		or (type(http_request) == "function" and http_request)
		or (syn and syn.request)
		or (http and http.request)
		or (fluxus and fluxus.request)
		or (krnl and krnl.request)

	if type(requestFn) == "function" then
		local ok, resposta = pcall(requestFn, opcoes)
		if not ok then
			return nil, tostring(resposta)
		end

		return resposta
	end

	local ok, resposta = pcall(function()
		return HttpService:RequestAsync({
			Url = opcoes.Url,
			Method = opcoes.Method,
			Headers = opcoes.Headers,
			Body = opcoes.Body
		})
	end)

	if not ok then
		return nil, tostring(resposta)
	end

	return resposta
end

local function validarKeyRemota(key)
	key = tostring(key or ""):gsub("^%s+", ""):gsub("%s+$", "")
	if #key < 12 then
		return false, "Digite uma key valida"
	end

	local corpo = HttpService:JSONEncode({
		key = key,
		product = KEY_CONFIG.product,
		user_id = tostring(player.UserId),
		username = player.Name
	})

	local resposta, erro = requisicaoKey({
		Url = KEY_CONFIG.apiUrl,
		Method = "POST",
		Headers = {
			["Content-Type"] = "application/json",
			["Accept"] = "application/json"
		},
		Body = corpo
	})

	if not resposta then
		return false, "API indisponivel: " .. tostring(erro)
	end

	local statusCode = resposta.StatusCode or resposta.Status or 0
	local respostaCorpo = resposta.Body or resposta.body or ""
	local okJson, dados = pcall(
		HttpService.JSONDecode,
		HttpService,
		respostaCorpo
	)

	if not okJson or type(dados) ~= "table" then
		return false, "Resposta invalida da API"
	end

	if statusCode < 200 or statusCode >= 300 or not dados.valid then
		return false, dados.message or "Key recusada"
	end

	LIMA_ENV.LIMA_LICENSE = dados.license
	return true, dados.message or "Key validada", dados
end

local function lerKeySalva()
	if type(isfile) ~= "function"
		or type(readfile) ~= "function"
		or not isfile(KEY_CONFIG.saveFile) then
		return nil
	end

	local ok, key = pcall(readfile, KEY_CONFIG.saveFile)
	return ok and key or nil
end

local function salvarKey(key)
	if type(writefile) == "function" then
		pcall(writefile, KEY_CONFIG.saveFile, key)
	end
end

local function cantoKey(objeto, raio)
	local canto = Instance.new("UICorner")
	canto.CornerRadius = UDim.new(0, raio)
	canto.Parent = objeto
end

local function bordaKey(objeto, cor, transparencia)
	local borda = Instance.new("UIStroke")
	borda.Color = cor
	borda.Transparency = transparencia or 0
	borda.Thickness = 1
	borda.Parent = objeto
end

local function solicitarKey()
	local keySalva = lerKeySalva()
	if keySalva then
		local valida = validarKeyRemota(keySalva)
		if valida then
			return true
		end
	end

	local autorizada = false
	local fechada = false
	local keyGui = Instance.new("ScreenGui")
	keyGui.Name = "LimaScriptKey"
	keyGui.ResetOnSpawn = false
	keyGui.DisplayOrder = 1000000
	keyGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	keyGui.Parent = playerGui

	local fundo = Instance.new("Frame")
	fundo.AnchorPoint = Vector2.new(0.5, 0.5)
	fundo.Position = UDim2.new(0.5, 0, 0.5, 0)
	fundo.Size = UDim2.new(0, 430, 0, 292)
	fundo.BackgroundColor3 = Color3.fromRGB(8, 9, 13)
	fundo.BorderSizePixel = 0
	fundo.Parent = keyGui
	cantoKey(fundo, 16)
	bordaKey(fundo, Color3.fromRGB(73, 82, 104), 0.15)

	local escala = Instance.new("UIScale")
	local camera = workspace.CurrentCamera
	local viewport = camera and camera.ViewportSize or Vector2.new(800, 600)
	escala.Scale = math.clamp(
		math.min((viewport.X - 24) / 430, (viewport.Y - 24) / 292),
		0.62,
		1
	)
	escala.Parent = fundo

	local topo = Instance.new("Frame")
	topo.Size = UDim2.new(1, 0, 0, 3)
	topo.BackgroundColor3 = Color3.fromRGB(142, 169, 255)
	topo.BorderSizePixel = 0
	topo.Parent = fundo

	local logo = Instance.new("TextLabel")
	logo.Position = UDim2.new(0, 22, 0, 20)
	logo.Size = UDim2.new(0, 42, 0, 42)
	logo.BackgroundColor3 = Color3.fromRGB(142, 169, 255)
	logo.BorderSizePixel = 0
	logo.Text = "L"
	logo.TextColor3 = Color3.fromRGB(7, 8, 11)
	logo.TextSize = 20
	logo.Font = Enum.Font.GothamBlack
	logo.Parent = fundo
	cantoKey(logo, 11)

	local titulo = Instance.new("TextLabel")
	titulo.Position = UDim2.new(0, 78, 0, 20)
	titulo.Size = UDim2.new(1, -100, 0, 22)
	titulo.BackgroundTransparency = 1
	titulo.Text = "LIMA SCRIPT"
	titulo.TextColor3 = Color3.fromRGB(244, 246, 250)
	titulo.TextSize = 17
	titulo.Font = Enum.Font.GothamBlack
	titulo.TextXAlignment = Enum.TextXAlignment.Left
	titulo.Parent = fundo

	local subtitulo = Instance.new("TextLabel")
	subtitulo.Position = UDim2.new(0, 78, 0, 43)
	subtitulo.Size = UDim2.new(1, -100, 0, 18)
	subtitulo.BackgroundTransparency = 1
	subtitulo.Text = "CENTRAL DE ACESSO"
	subtitulo.TextColor3 = Color3.fromRGB(139, 145, 160)
	subtitulo.TextSize = 9
	subtitulo.Font = Enum.Font.GothamBold
	subtitulo.TextXAlignment = Enum.TextXAlignment.Left
	subtitulo.Parent = fundo

	local descricao = Instance.new("TextLabel")
	descricao.Position = UDim2.new(0, 22, 0, 83)
	descricao.Size = UDim2.new(1, -44, 0, 35)
	descricao.BackgroundTransparency = 1
	descricao.Text = "Insira sua key para liberar o painel. A licenca sera vinculada a esta conta."
	descricao.TextColor3 = Color3.fromRGB(176, 181, 193)
	descricao.TextSize = 11
	descricao.Font = Enum.Font.Gotham
	descricao.TextWrapped = true
	descricao.TextXAlignment = Enum.TextXAlignment.Left
	descricao.Parent = fundo

	local entrada = Instance.new("TextBox")
	entrada.Position = UDim2.new(0, 22, 0, 130)
	entrada.Size = UDim2.new(1, -44, 0, 43)
	entrada.BackgroundColor3 = Color3.fromRGB(16, 18, 24)
	entrada.BorderSizePixel = 0
	entrada.ClearTextOnFocus = false
	entrada.PlaceholderText = "LIMA-XXXX-XXXX-XXXX"
	entrada.PlaceholderColor3 = Color3.fromRGB(94, 101, 119)
	entrada.Text = ""
	entrada.TextColor3 = Color3.fromRGB(244, 246, 250)
	entrada.TextSize = 12
	entrada.Font = Enum.Font.Code
	entrada.Parent = fundo
	cantoKey(entrada, 9)
	bordaKey(entrada, Color3.fromRGB(48, 53, 66), 0.12)

	local status = Instance.new("TextLabel")
	status.Position = UDim2.new(0, 22, 0, 178)
	status.Size = UDim2.new(1, -44, 0, 22)
	status.BackgroundTransparency = 1
	status.Text = "Aguardando uma key"
	status.TextColor3 = Color3.fromRGB(139, 145, 160)
	status.TextSize = 9
	status.Font = Enum.Font.GothamMedium
	status.TextXAlignment = Enum.TextXAlignment.Left
	status.Parent = fundo

	local validar = Instance.new("TextButton")
	validar.Position = UDim2.new(0, 22, 1, -62)
	validar.Size = UDim2.new(0.6, -5, 0, 40)
	validar.BackgroundColor3 = Color3.fromRGB(142, 169, 255)
	validar.BorderSizePixel = 0
	validar.AutoButtonColor = false
	validar.Text = "VALIDAR KEY"
	validar.TextColor3 = Color3.fromRGB(7, 8, 11)
	validar.TextSize = 10
	validar.Font = Enum.Font.GothamBold
	validar.Parent = fundo
	cantoKey(validar, 9)

	local site = Instance.new("TextButton")
	site.Position = UDim2.new(0.6, 27, 1, -62)
	site.Size = UDim2.new(0.4, -49, 0, 40)
	site.BackgroundColor3 = Color3.fromRGB(18, 20, 27)
	site.BorderSizePixel = 0
	site.AutoButtonColor = false
	site.Text = "COPIAR SITE"
	site.TextColor3 = Color3.fromRGB(244, 246, 250)
	site.TextSize = 10
	site.Font = Enum.Font.GothamBold
	site.Parent = fundo
	cantoKey(site, 9)
	bordaKey(site, Color3.fromRGB(48, 53, 66), 0.12)

	local validando = false
	local function executarValidacao()
		if validando then return end
		validando = true
		validar.Text = "VALIDANDO..."
		status.Text = "Conectando com a API"
		status.TextColor3 = Color3.fromRGB(142, 169, 255)

		task.spawn(function()
			local key = entrada.Text
			local valida, mensagem = validarKeyRemota(key)

			if valida then
				salvarKey(key)
				status.Text = mensagem
				status.TextColor3 = Color3.fromRGB(142, 220, 174)
				validar.Text = "ACESSO LIBERADO"
				autorizada = true
				task.wait(0.45)
				keyGui:Destroy()
			else
				status.Text = mensagem
				status.TextColor3 = Color3.fromRGB(255, 126, 139)
				validar.Text = "VALIDAR KEY"
				validando = false
			end
		end)
	end

	validar.MouseButton1Click:Connect(executarValidacao)
	entrada.FocusLost:Connect(function(enterPressed)
		if enterPressed then
			executarValidacao()
		end
	end)

	site.MouseButton1Click:Connect(function()
		if type(setclipboard) == "function" then
			setclipboard(KEY_CONFIG.siteUrl)
			status.Text = "Link copiado"
		else
			status.Text = KEY_CONFIG.siteUrl
		end
		status.TextColor3 = Color3.fromRGB(142, 169, 255)
	end)

	keyGui.Destroying:Connect(function()
		fechada = true
	end)

	repeat
		task.wait(0.1)
	until autorizada or fechada

	return autorizada
end

if not solicitarKey() then
	warn("LIMA SCRIPT: acesso nao autorizado")
	return
end

-- ========================================================
-- INTERFACE FUTURISTA
-- ========================================================

local UI_FUNDO = Color3.fromRGB(6, 7, 10)
local UI_SIDEBAR = Color3.fromRGB(10, 11, 15)
local UI_PAINEL = Color3.fromRGB(13, 15, 20)
local UI_CARD = Color3.fromRGB(18, 20, 27)
local UI_CARD_HOVER = Color3.fromRGB(25, 28, 37)
local UI_BORDA = Color3.fromRGB(48, 53, 66)
local UI_BORDA_FORTE = Color3.fromRGB(78, 88, 109)
local UI_TEXTO = Color3.fromRGB(244, 246, 250)
local UI_TEXTO_FRACO = Color3.fromRGB(139, 145, 160)
local UI_ACENTO = Color3.fromRGB(142, 169, 255)
local UI_PRETO = Color3.fromRGB(7, 8, 11)

local TEMAS_LIMA = {
	["LIMA ICE"] = Color3.fromRGB(142, 169, 255),
	["MONO"] = Color3.fromRGB(235, 237, 243),
	["STEEL"] = Color3.fromRGB(128, 199, 211)
}

local animacoesAtivas = true
local escalaManual = 1
local sombrasAtivas = true
local temaVisualAtual = "LIMA ICE"
local paginaAtual = "Principal"
local menuFasesAberto = false
local interfaceMinimizada = false
local atualizadoresFuturistas = {}
local objetosAcento = {}

local function uiNovo(classe, propriedades, parent)
	local objeto = Instance.new(classe)

	for propriedade, valor in pairs(propriedades or {}) do
		objeto[propriedade] = valor
	end

	for _, propriedadeCor in ipairs({
		"BackgroundColor3",
		"TextColor3",
		"ImageColor3",
		"Color"
	}) do
		if propriedades
			and propriedades[propriedadeCor] == UI_ACENTO then
			table.insert(objetosAcento, {
				objeto = objeto,
				propriedade = propriedadeCor
			})
		end
	end

	objeto.Parent = parent
	return objeto
end

local function uiCanto(objeto, raio)
	return uiNovo("UICorner", {
		CornerRadius = UDim.new(0, raio or 8)
	}, objeto)
end

local function uiBorda(objeto, cor, transparencia, espessura)
	return uiNovo("UIStroke", {
		Color = cor or UI_BORDA,
		Transparency = transparencia or 0,
		Thickness = espessura or 1
	}, objeto)
end

local function uiTween(objeto, tempo, propriedades, estilo, direcao)
	if not animacoesAtivas or tempo <= 0 then
		for propriedade, valor in pairs(propriedades) do
			objeto[propriedade] = valor
		end
		return nil
	end

	local tween = TweenService:Create(
		objeto,
		TweenInfo.new(
			tempo,
			estilo or Enum.EasingStyle.Quint,
			direcao or Enum.EasingDirection.Out
		),
		propriedades
	)
	tween:Play()
	return tween
end

local function uiTexto(parent, texto, posicao, tamanho, tamanhoTexto, cor, fonte)
	return uiNovo("TextLabel", {
		Position = posicao,
		Size = tamanho,
		BackgroundTransparency = 1,
		Text = texto,
		TextColor3 = cor or UI_TEXTO,
		TextSize = tamanhoTexto or 12,
		Font = fonte or Enum.Font.Gotham,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Center,
		TextTruncate = Enum.TextTruncate.AtEnd
	}, parent)
end

local function uiParent()
	local parent = playerGui

	pcall(function()
		if type(gethui) == "function" then
			parent = gethui()
		else
			parent = CoreGui
		end
	end)

	return parent
end

local parentFuturista = uiParent()

for _, parent in ipairs({parentFuturista, playerGui, CoreGui}) do
	pcall(function()
		if not parent then return end

		for _, nome in ipairs({
			"UltraHubParkour",
			"LimaScriptGui",
			"LimaScriptFuture"
		}) do
			local antiga = parent:FindFirstChild(nome)
			if antiga then antiga:Destroy() end
		end
	end)
end

local FutureGui = uiNovo("ScreenGui", {
	Name = "LimaScriptFuture",
	ResetOnSpawn = false,
	IgnoreGuiInset = false,
	DisplayOrder = 999999,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, nil)

pcall(function()
	if syn and syn.protect_gui then
		syn.protect_gui(FutureGui)
	end
end)

local inseriuFuture = pcall(function()
	FutureGui.Parent = parentFuturista
end)

if not inseriuFuture or not FutureGui.Parent then
	FutureGui.Parent = playerGui
end

local Glow = uiNovo("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 7),
	Size = UDim2.new(0, 778, 0, 508),
	BackgroundColor3 = Color3.fromRGB(0, 0, 0),
	BackgroundTransparency = 0.42,
	BorderSizePixel = 0
}, FutureGui)
uiCanto(Glow, 17)

local Main = uiNovo("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 0),
	Size = UDim2.new(0, 760, 0, 490),
	BackgroundColor3 = UI_FUNDO,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Active = true
}, FutureGui)
uiCanto(Main, 14)
uiBorda(Main, UI_BORDA_FORTE, 0.12, 1)

local MainGradient = uiNovo("UIGradient", {
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(17, 18, 23)),
		ColorSequenceKeypoint.new(0.45, UI_FUNDO),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(8, 9, 12))
	}),
	Rotation = 115
}, Main)

local MainScale = uiNovo("UIScale", {
	Scale = 0.94
}, Main)

local function atualizarEscalaFuturista()
	local camera = workspace.CurrentCamera
	if not camera then return end

	local viewport = camera.ViewportSize
	local escalaTela = math.min(
		1,
		(viewport.X - 24) / 760,
		(viewport.Y - 24) / 490
	)

	MainScale.Scale = math.clamp(escalaTela * escalaManual, 0.42, 1.12)
	Glow.Size = UDim2.new(
		0,
		778 * MainScale.Scale,
		0,
		508 * MainScale.Scale
	)
end

atualizarEscalaFuturista()

if workspace.CurrentCamera then
	conectarPersistente(
		workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"),
		atualizarEscalaFuturista
	)
end

conectarPersistente(workspace:GetPropertyChangedSignal("CurrentCamera"), function()
	task.wait()
	atualizarEscalaFuturista()
end)

local AccentTop = uiNovo("Frame", {
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, 0, 0, 2),
	BackgroundColor3 = UI_ACENTO,
	BackgroundTransparency = 0.18,
	BorderSizePixel = 0,
	ZIndex = 20
}, Main)

local AccentGradient = uiNovo("UIGradient", {
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, UI_FUNDO),
		ColorSequenceKeypoint.new(0.48, UI_ACENTO),
		ColorSequenceKeypoint.new(1, UI_FUNDO)
	}),
	Offset = Vector2.new(-1, 0)
}, AccentTop)

TweenService:Create(
	AccentGradient,
	TweenInfo.new(2.4, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1),
	{ Offset = Vector2.new(1, 0) }
):Play()

local LogoGradient

local function aplicarTemaVisual(nomeTema)
	local novaCor = TEMAS_LIMA[nomeTema]
	if not novaCor then return false end

	UI_ACENTO = novaCor
	temaVisualAtual = nomeTema

	for indice = #objetosAcento, 1, -1 do
		local registro = objetosAcento[indice]
		local objeto = registro.objeto

		if objeto and objeto.Parent then
			pcall(function()
				objeto[registro.propriedade] = novaCor
			end)
		else
			table.remove(objetosAcento, indice)
		end
	end

	AccentGradient.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, UI_FUNDO),
		ColorSequenceKeypoint.new(0.48, novaCor),
		ColorSequenceKeypoint.new(1, UI_FUNDO)
	})

	if LogoGradient then
		LogoGradient.Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, Color3.fromRGB(224, 230, 250)),
			ColorSequenceKeypoint.new(1, novaCor)
		})
	end

	for _, atualizar in ipairs(atualizadoresFuturistas) do
		atualizar()
	end

	atualizarInterface()
	return true
end

local Sidebar = uiNovo("Frame", {
	Position = UDim2.new(0, 8, 0, 8),
	Size = UDim2.new(0, 168, 1, -16),
	BackgroundColor3 = UI_SIDEBAR,
	BackgroundTransparency = 0,
	BorderSizePixel = 0
}, Main)
uiCanto(Sidebar, 11)
uiBorda(Sidebar, UI_BORDA, 0.15, 1)

uiNovo("Frame", {
	Position = UDim2.new(0, 12, 0, 72),
	Size = UDim2.new(1, -24, 0, 1),
	BackgroundColor3 = UI_BORDA_FORTE,
	BackgroundTransparency = 0.5,
	BorderSizePixel = 0
}, Sidebar)

local LogoBox = uiNovo("Frame", {
	Position = UDim2.new(0, 14, 0, 14),
	Size = UDim2.new(0, 40, 0, 40),
	BackgroundColor3 = UI_ACENTO,
	BorderSizePixel = 0
}, Sidebar)
uiCanto(LogoBox, 10)
uiBorda(LogoBox, Color3.fromRGB(255, 255, 255), 0.72, 1)

LogoGradient = uiNovo("UIGradient", {
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(205, 216, 255)),
		ColorSequenceKeypoint.new(1, UI_ACENTO)
	}),
	Rotation = 135
}, LogoBox)

uiTexto(
	LogoBox,
	"L",
	UDim2.new(0, 0, 0, 0),
	UDim2.new(1, 0, 1, 0),
	20,
	UI_PRETO,
	Enum.Font.GothamBlack
).TextXAlignment = Enum.TextXAlignment.Center

uiTexto(
	Sidebar,
	"LIMA SCRIPT",
	UDim2.new(0, 62, 0, 17),
	UDim2.new(0, 94, 0, 19),
	14,
	UI_TEXTO,
	Enum.Font.GothamBlack
)

uiTexto(
	Sidebar,
	"MONO CONTROL",
	UDim2.new(0, 62, 0, 37),
	UDim2.new(0, 94, 0, 13),
	8,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)

uiTexto(
	Sidebar,
	"MENU",
	UDim2.new(0, 16, 0, 88),
	UDim2.new(1, -32, 0, 14),
	8,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)

local Content = uiNovo("Frame", {
	Position = UDim2.new(0, 184, 0, 0),
	Size = UDim2.new(1, -184, 1, 0),
	BackgroundTransparency = 1,
	ClipsDescendants = true
}, Main)

local Topbar = uiNovo("Frame", {
	Position = UDim2.new(0, 8, 0, 8),
	Size = UDim2.new(1, -16, 0, 58),
	BackgroundColor3 = UI_PAINEL,
	BackgroundTransparency = 0,
	BorderSizePixel = 0,
	Active = true
}, Content)
uiCanto(Topbar, 10)
uiBorda(Topbar, UI_BORDA, 0.2, 1)

uiNovo("Frame", {
	Position = UDim2.new(0, 14, 1, -1),
	Size = UDim2.new(0, 46, 0, 1),
	BackgroundColor3 = UI_ACENTO,
	BackgroundTransparency = 0.1,
	BorderSizePixel = 0
}, Topbar)

local PageTitle = uiTexto(
	Topbar,
	"DASHBOARD",
	UDim2.new(0, 18, 0, 9),
	UDim2.new(0, 280, 0, 20),
	14,
	UI_TEXTO,
	Enum.Font.GothamBold
)

local PageSubtitle = uiTexto(
	Topbar,
	"Controle central do percurso automatico",
	UDim2.new(0, 18, 0, 31),
	UDim2.new(0, 350, 0, 15),
	9,
	UI_TEXTO_FRACO,
	Enum.Font.Gotham
)

local OnlineBadge = uiNovo("Frame", {
	Position = UDim2.new(1, -164, 0, 16),
	Size = UDim2.new(0, 82, 0, 26),
	BackgroundColor3 = UI_CARD,
	BorderSizePixel = 0
}, Topbar)
uiCanto(OnlineBadge, 13)
uiBorda(OnlineBadge, UI_BORDA, 0.25, 1)

local OnlineBadgeDot = uiNovo("Frame", {
	Position = UDim2.new(0, 10, 0.5, -3),
	Size = UDim2.new(0, 6, 0, 6),
	BackgroundColor3 = UI_ACENTO,
	BorderSizePixel = 0
}, OnlineBadge)
uiCanto(OnlineBadgeDot, 6)

local OnlineBadgeText = uiTexto(
	OnlineBadge,
	"SISTEMA",
	UDim2.new(0, 23, 0, 0),
	UDim2.new(1, -29, 1, 0),
	8,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)

local Minimize = uiNovo("TextButton", {
	Position = UDim2.new(1, -72, 0, 15),
	Size = UDim2.new(0, 28, 0, 28),
	BackgroundColor3 = UI_CARD,
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Text = "-",
	TextColor3 = UI_TEXTO,
	TextSize = 17,
	Font = Enum.Font.GothamBold
}, Topbar)
uiCanto(Minimize, 7)
uiBorda(Minimize, UI_BORDA, 0.2, 1)

local Hide = uiNovo("TextButton", {
	Position = UDim2.new(1, -38, 0, 15),
	Size = UDim2.new(0, 28, 0, 28),
	BackgroundColor3 = UI_CARD,
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Text = "X",
	TextColor3 = UI_TEXTO_FRACO,
	TextSize = 10,
	Font = Enum.Font.GothamBold
}, Topbar)
uiCanto(Hide, 7)
uiBorda(Hide, UI_BORDA, 0.2, 1)

local PageHost = uiNovo("Frame", {
	Position = UDim2.new(0, 8, 0, 76),
	Size = UDim2.new(1, -16, 1, -84),
	BackgroundTransparency = 1,
	ClipsDescendants = true
}, Content)

local OpenButton = uiNovo("TextButton", {
	AnchorPoint = Vector2.new(1, 0.5),
	Position = UDim2.new(1, -18, 0.5, 0),
	Size = UDim2.new(0, 58, 0, 58),
	BackgroundColor3 = UI_ACENTO,
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Text = "L",
	TextColor3 = UI_PRETO,
	TextSize = 14,
	Font = Enum.Font.GothamBlack,
	Visible = false,
	ZIndex = 100,
	Active = true
}, FutureGui)
uiCanto(OpenButton, 15)
uiBorda(OpenButton, Color3.fromRGB(255, 255, 255), 0.35, 1)

local OpenScale = uiNovo("UIScale", { Scale = 1 }, OpenButton)

local function uiAnimarBotao(botao, primario)
	local function corBase()
		return primario and UI_ACENTO or UI_CARD
	end

	local function corHover()
		return primario
			and UI_TEXTO
			or UI_CARD_HOVER
	end

	botao.MouseEnter:Connect(function()
		uiTween(botao, 0.16, { BackgroundColor3 = corHover() })
	end)

	botao.MouseLeave:Connect(function()
		uiTween(botao, 0.16, { BackgroundColor3 = corBase() })
	end)

	botao.MouseButton1Down:Connect(function()
		uiTween(botao, 0.08, {
			BackgroundColor3 = primario
				and Color3.fromRGB(208, 210, 218)
				or Color3.fromRGB(30, 31, 38)
		})
	end)

	botao.MouseButton1Up:Connect(function()
		uiTween(botao, 0.12, { BackgroundColor3 = corHover() })
	end)
end

uiAnimarBotao(Minimize, false)
uiAnimarBotao(Hide, false)

local paginas = {}
local botoesNavegacao = {}

local informacoesPaginas = {
	Principal = {
		titulo = "PRINCIPAL",
		subtitulo = "Rota, fase e comandos do Auto Win"
	},
	Configuracoes = {
		titulo = "CONFIGURACOES",
		subtitulo = "Movimento, protecao e visual em um so lugar"
	}
}

local function criarPaginaFuture(nome)
	local pagina = uiNovo("CanvasGroup", {
		Name = nome,
		Position = UDim2.new(0, 0, 0, 0),
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		GroupTransparency = 1,
		Visible = false
	}, PageHost)

	paginas[nome] = pagina
	return pagina
end

local function mostrarPagina(nome)
	if paginaAtual == nome and paginas[nome].Visible then return end

	local anterior = paginas[paginaAtual]
	local proxima = paginas[nome]
	if not proxima then return end

	if anterior and anterior ~= proxima then
		uiTween(anterior, 0.13, {
			GroupTransparency = 1,
			Position = UDim2.new(0, -12, 0, 0)
		})
		task.delay(animacoesAtivas and 0.13 or 0, function()
			if anterior ~= paginas[paginaAtual] then
				anterior.Visible = false
			end
		end)
	end

	paginaAtual = nome
	proxima.Visible = true
	proxima.Position = UDim2.new(0, 14, 0, 0)
	proxima.GroupTransparency = 1
	uiTween(proxima, 0.22, {
		GroupTransparency = 0,
		Position = UDim2.new(0, 0, 0, 0)
	})

	local info = informacoesPaginas[nome]
	PageTitle.Text = info.titulo
	PageSubtitle.Text = info.subtitulo

	for nomeBotao, dados in pairs(botoesNavegacao) do
		local ativo = nomeBotao == nome
		uiTween(dados.botao, 0.16, {
			BackgroundColor3 = ativo and UI_CARD_HOVER or UI_SIDEBAR
		})
		uiTween(dados.barra, 0.16, {
			BackgroundTransparency = ativo and 0 or 1
		})
		dados.texto.TextColor3 = ativo and UI_TEXTO or UI_TEXTO_FRACO
		dados.icone.TextColor3 = ativo and UI_ACENTO or UI_TEXTO_FRACO
		dados.iconeBox.BackgroundColor3 = ativo and UI_PAINEL or UI_CARD
		dados.stroke.Color = ativo and UI_BORDA_FORTE or UI_BORDA
		dados.stroke.Transparency = ativo and 0.18 or 0.7
	end
end

local navItens = {
	{"Principal", "Principal", "P", 108},
	{"Configuracoes", "Configuracoes", "C", 150}
}

for _, item in ipairs(navItens) do
	local nome, rotulo, icone, y = item[1], item[2], item[3], item[4]
	local botao = uiNovo("TextButton", {
		Position = UDim2.new(0, 10, 0, y),
		Size = UDim2.new(1, -20, 0, 34),
		BackgroundColor3 = UI_SIDEBAR,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = ""
	}, Sidebar)
	uiCanto(botao, 7)
	local navStroke = uiBorda(botao, UI_BORDA, 0.7, 1)

	local barra = uiNovo("Frame", {
		Position = UDim2.new(0, 0, 0.5, -8),
		Size = UDim2.new(0, 2, 0, 16),
		BackgroundColor3 = UI_ACENTO,
		BackgroundTransparency = 1,
		BorderSizePixel = 0
	}, botao)
	uiCanto(barra, 2)

	local IconeBox = uiNovo("Frame", {
		Position = UDim2.new(0, 8, 0.5, -10),
		Size = UDim2.new(0, 20, 0, 20),
		BackgroundColor3 = UI_CARD,
		BorderSizePixel = 0
	}, botao)
	uiCanto(IconeBox, 6)
	uiBorda(IconeBox, UI_BORDA, 0.45, 1)

	local IconeTexto = uiTexto(
		IconeBox,
		icone,
		UDim2.new(0, 0, 0, 0),
		UDim2.new(1, 0, 1, 0),
		8,
		UI_TEXTO_FRACO,
		Enum.Font.GothamBold
	)
	IconeTexto.TextXAlignment = Enum.TextXAlignment.Center

	local texto = uiTexto(
		botao,
		rotulo,
		UDim2.new(0, 38, 0, 0),
		UDim2.new(1, -46, 1, 0),
		10,
		UI_TEXTO_FRACO,
		Enum.Font.GothamMedium
	)

	botoesNavegacao[nome] = {
		botao = botao,
		barra = barra,
		texto = texto,
		icone = IconeTexto,
		iconeBox = IconeBox,
		stroke = navStroke
	}

	botao.MouseEnter:Connect(function()
		if paginaAtual ~= nome then
			uiTween(botao, 0.14, { BackgroundColor3 = UI_CARD })
		end
	end)

	botao.MouseLeave:Connect(function()
		if paginaAtual ~= nome then
			uiTween(botao, 0.14, { BackgroundColor3 = UI_SIDEBAR })
		end
	end)

	botao.MouseButton1Click:Connect(function()
		mostrarPagina(nome)
	end)
end

table.insert(atualizadoresFuturistas, function()
	for nome, dados in pairs(botoesNavegacao) do
		local ativo = paginaAtual == nome
		dados.botao.BackgroundColor3 = ativo and UI_CARD_HOVER or UI_SIDEBAR
		dados.barra.BackgroundTransparency = ativo and 0 or 1
		dados.texto.TextColor3 = ativo and UI_TEXTO or UI_TEXTO_FRACO
		dados.icone.TextColor3 = ativo and UI_ACENTO or UI_TEXTO_FRACO
		dados.iconeBox.BackgroundColor3 = ativo and UI_PAINEL or UI_CARD
		dados.stroke.Color = ativo and UI_BORDA_FORTE or UI_BORDA
		dados.stroke.Transparency = ativo and 0.18 or 0.7
	end
end)

local SidebarFooter = uiNovo("Frame", {
	Position = UDim2.new(0, 12, 1, -70),
	Size = UDim2.new(1, -24, 0, 52),
	BackgroundColor3 = UI_CARD,
	BorderSizePixel = 0
}, Sidebar)
uiCanto(SidebarFooter, 8)
uiBorda(SidebarFooter, UI_BORDA, 0.35, 1)

local StatusDot = uiNovo("Frame", {
	Position = UDim2.new(0, 12, 0, 12),
	Size = UDim2.new(0, 8, 0, 8),
	BackgroundColor3 = UI_ACENTO,
	BorderSizePixel = 0
}, SidebarFooter)
uiCanto(StatusDot, 8)

uiTexto(
	SidebarFooter,
	"PRONTO",
	UDim2.new(0, 28, 0, 6),
	UDim2.new(1, -36, 0, 16),
	8,
	UI_TEXTO,
	Enum.Font.GothamBold
)

local SidebarPhase = uiTexto(
	SidebarFooter,
	faseSelecionada .. " selecionada",
	UDim2.new(0, 12, 0, 27),
	UDim2.new(1, -24, 0, 14),
	8,
	UI_TEXTO_FRACO,
	Enum.Font.Gotham
)

TweenService:Create(
	StatusDot,
	TweenInfo.new(0.9, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
	{ BackgroundTransparency = 0.65 }
):Play()

local function criarCardFuture(parent, posicao, tamanho, titulo, descricao)
	local card = uiNovo("Frame", {
		Position = posicao,
		Size = tamanho,
		BackgroundColor3 = UI_CARD,
		BorderSizePixel = 0
	}, parent)
	uiCanto(card, 10)
	local stroke = uiBorda(card, UI_BORDA, 0.16, 1)

	local marcador = uiNovo("Frame", {
		Position = UDim2.new(0, 0, 0, 14),
		Size = UDim2.new(0, 2, 0, 20),
		BackgroundColor3 = UI_ACENTO,
		BackgroundTransparency = 0.08,
		BorderSizePixel = 0
	}, card)
	uiCanto(marcador, 2)

	uiTexto(
		card,
		titulo,
		UDim2.new(0, 16, 0, 10),
		UDim2.new(1, -32, 0, 18),
		10,
		UI_TEXTO,
		Enum.Font.GothamBold
	)

	if descricao then
		uiTexto(
			card,
			descricao,
			UDim2.new(0, 16, 0, 29),
			UDim2.new(1, -32, 0, 15),
			8,
			UI_TEXTO_FRACO,
			Enum.Font.Gotham
		)
	end

	return card, stroke
end

local function criarBotaoFuture(parent, texto, posicao, tamanho, primario)
	local botao = uiNovo("TextButton", {
		Position = posicao,
		Size = tamanho,
		BackgroundColor3 = primario and UI_ACENTO or UI_CARD,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = texto,
		TextColor3 = primario and UI_PRETO or UI_TEXTO,
		TextSize = 9,
		Font = Enum.Font.GothamBold
	}, parent)
	uiCanto(botao, 7)
	uiBorda(botao, primario and UI_ACENTO or UI_BORDA, primario and 1 or 0.2, 1)
	uiAnimarBotao(botao, primario)
	return botao
end

local DashboardPage = criarPaginaFuture("Principal")
local RoutePage = DashboardPage
local SettingsPage = criarPaginaFuture("Configuracoes")

local SettingsContent = uiNovo("ScrollingFrame", {
	Position = UDim2.new(0, 0, 0, 0),
	Size = UDim2.new(1, 0, 1, 0),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	CanvasSize = UDim2.new(0, 0, 0, 1040),
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = UI_ACENTO,
	ScrollingDirection = Enum.ScrollingDirection.Y
}, SettingsPage)

local MovementPage = SettingsContent
local ProtectionPage = SettingsContent
local InterfacePage = SettingsContent

local HeroCard = criarCardFuture(
	DashboardPage,
	UDim2.new(0, 0, 0, 0),
	UDim2.new(1, 0, 0, 114),
	"AUTO WIN",
	"Escolha a fase e pressione iniciar"
)

local HeroStatus = uiTexto(
	HeroCard,
	statusAtual,
	UDim2.new(0, 14, 0, 53),
	UDim2.new(1, -190, 0, 22),
	13,
	UI_TEXTO,
	Enum.Font.GothamBold
)

local HeroRoute = uiTexto(
	HeroCard,
	"Fase 1  /  " .. faseSelecionada,
	UDim2.new(0, 14, 0, 78),
	UDim2.new(1, -190, 0, 17),
	9,
	UI_TEXTO_FRACO,
	Enum.Font.GothamMedium
)

local StartFuture = criarBotaoFuture(
	HeroCard,
	"INICIAR",
	UDim2.new(1, -166, 0, 54),
	UDim2.new(0, 150, 0, 42),
	true
)

local StatRoute = criarCardFuture(
	DashboardPage,
	UDim2.new(0, 0, 0, 128),
	UDim2.new(0.32, -6, 0, 82),
	"DESTINO",
	nil
)
local StatPhaseValue = uiTexto(
	StatRoute,
	faseSelecionada,
	UDim2.new(0, 14, 0, 36),
	UDim2.new(1, -28, 0, 28),
	18,
	UI_TEXTO,
	Enum.Font.GothamBlack
)

local StatProgress = criarCardFuture(
	DashboardPage,
	UDim2.new(0.34, 0, 0, 128),
	UDim2.new(0.32, -6, 0, 82),
	"PROGRESSO",
	nil
)
local StatProgressValue = uiTexto(
	StatProgress,
	"0 / 0",
	UDim2.new(0, 14, 0, 36),
	UDim2.new(1, -28, 0, 28),
	18,
	UI_TEXTO,
	Enum.Font.GothamBlack
)

local StatCycle = criarCardFuture(
	DashboardPage,
	UDim2.new(0.68, 0, 0, 128),
	UDim2.new(0.32, 0, 0, 82),
	"CICLO",
	nil
)
local StatCycleValue = uiTexto(
	StatCycle,
	"00",
	UDim2.new(0, 14, 0, 36),
	UDim2.new(1, -28, 0, 28),
	18,
	UI_TEXTO,
	Enum.Font.GothamBlack
)

local RouteSelectCard = criarCardFuture(
	RoutePage,
	UDim2.new(0, 0, 0, 224),
	UDim2.new(1, 0, 0, 84),
	"ESCOLHER FASE",
	"O caminho sempre comeca na Fase 1"
)

local PhaseSelectFuture = criarBotaoFuture(
	RouteSelectCard,
	faseSelecionada,
	UDim2.new(0, 16, 0, 46),
	UDim2.new(1, -32, 0, 28),
	false
)
PhaseSelectFuture.TextXAlignment = Enum.TextXAlignment.Left
uiNovo("UIPadding", { PaddingLeft = UDim.new(0, 12) }, PhaseSelectFuture)

local PhaseArrowFuture = uiTexto(
	PhaseSelectFuture,
	"v",
	UDim2.new(1, -30, 0, 0),
	UDim2.new(0, 24, 1, 0),
	10,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)
PhaseArrowFuture.TextXAlignment = Enum.TextXAlignment.Center

local RouteActionCard = criarCardFuture(
	RoutePage,
	UDim2.new(0, 0, 0, 320),
	UDim2.new(1, 0, 0, 74),
	"COMANDOS",
	nil
)

local RouteStart = criarBotaoFuture(
	RouteActionCard,
	"INICIAR LOOP",
	UDim2.new(0, 14, 0, 32),
	UDim2.new(0.49, -18, 0, 32),
	true
)

local SaveStart = criarBotaoFuture(
	RouteActionCard,
	"DEFINIR INICIO AQUI",
	UDim2.new(0.49, 4, 0, 32),
	UDim2.new(0.51, -18, 0, 32),
	false
)

local PhaseDropdownAltura = 98

local PhaseDropdown = uiNovo("ScrollingFrame", {
	Position = UDim2.new(0, 16, 0, 302),
	Size = UDim2.new(1, -32, 0, 0),
	BackgroundColor3 = UI_PAINEL,
	BorderSizePixel = 0,
	Active = true,
	ScrollingEnabled = false,
	ScrollBarThickness = 0,
	ScrollBarImageColor3 = UI_ACENTO,
	CanvasSize = UDim2.new(0, 0, 0, PhaseDropdownAltura),
	Visible = false,
	ZIndex = 60,
	ClipsDescendants = true
}, RoutePage)
uiCanto(PhaseDropdown, 8)
uiBorda(PhaseDropdown, UI_BORDA_FORTE, 0.08, 1)

uiNovo("UIPadding", {
	PaddingTop = UDim.new(0, 6),
	PaddingBottom = UDim.new(0, 6),
	PaddingLeft = UDim.new(0, 6),
	PaddingRight = UDim.new(0, 6)
}, PhaseDropdown)

uiNovo("UIGridLayout", {
	SortOrder = Enum.SortOrder.LayoutOrder,
	CellPadding = UDim2.new(0, 4, 0, 4),
	CellSize = UDim2.new(0.333, -6, 0, 18),
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	VerticalAlignment = Enum.VerticalAlignment.Top
}, PhaseDropdown)

local function selecionarFaseFuture(nomeFase)
	local agora = os.clock()
	if agora - ultimoComandoFase < TEMPORIZACAO.debounceComando then
		return
	end
	ultimoComandoFase = agora

	faseSelecionada = nomeFase
	menuFasesAberto = false
	PhaseArrowFuture.Text = "v"
	uiTween(PhaseDropdown, 0.16, { Size = UDim2.new(1, -32, 0, 0) })

	task.delay(animacoesAtivas and 0.16 or 0, function()
		PhaseDropdown.Visible = false
	end)

	if autoWinAtivo then
		cancelarTweenAutoWin()
		autoWinAtivo = false
		geracaoAutoWin = geracaoAutoWin + 1
		local geracaoDaTroca = geracaoAutoWin
		task.delay(TEMPORIZACAO.trocaFase, function()
			if geracaoAutoWin == geracaoDaTroca
				and not autoWinAtivo then
				iniciarLoop()
			end
		end)
	else
		definirStatus(nomeFase .. " selecionada")
	end
end

local opcoesFasesFuture = {}

for numeroFase = 1, 12 do
	local nomeFase = "Fase " .. numeroFase
	local opcao = uiNovo("TextButton", {
		Size = UDim2.new(0, 0, 0, 18),
		BackgroundColor3 = UI_PAINEL,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = string.format("FASE %02d", numeroFase),
		TextColor3 = UI_TEXTO_FRACO,
		TextSize = 8,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Center,
		ZIndex = 61,
		LayoutOrder = numeroFase
	}, PhaseDropdown)
	uiCanto(opcao, 5)
	uiBorda(opcao, UI_BORDA, 0.38, 1)

	opcao.MouseEnter:Connect(function()
		uiTween(opcao, 0.12, {
			BackgroundColor3 = UI_CARD_HOVER,
			TextColor3 = UI_TEXTO
		})
	end)

	opcao.MouseLeave:Connect(function()
		local ativo = faseSelecionada == nomeFase
		uiTween(opcao, 0.12, {
			BackgroundColor3 = ativo and UI_CARD_HOVER or UI_PAINEL,
			TextColor3 = ativo and UI_ACENTO or UI_TEXTO_FRACO
		})
	end)

	opcao.MouseButton1Click:Connect(function()
		selecionarFaseFuture(nomeFase)
	end)

	table.insert(opcoesFasesFuture, {
		botao = opcao,
		nome = nomeFase
	})
end

table.insert(atualizadoresFuturistas, function()
	for _, dados in ipairs(opcoesFasesFuture) do
		local ativo = dados.nome == faseSelecionada
		dados.botao.BackgroundColor3 = ativo and UI_CARD_HOVER or UI_PAINEL
		dados.botao.TextColor3 = ativo and UI_ACENTO or UI_TEXTO_FRACO
	end
end)

PhaseSelectFuture.MouseButton1Click:Connect(function()
	menuFasesAberto = not menuFasesAberto
	PhaseArrowFuture.Text = menuFasesAberto and "^" or "v"

	if menuFasesAberto then
		PhaseDropdown.Visible = true
		PhaseDropdown.Size = UDim2.new(1, -32, 0, 0)
		uiTween(PhaseDropdown, 0.2, {
			Size = UDim2.new(1, -32, 0, PhaseDropdownAltura)
		})
	else
		uiTween(PhaseDropdown, 0.16, {
			Size = UDim2.new(1, -32, 0, 0)
		})
		task.delay(animacoesAtivas and 0.16 or 0, function()
			PhaseDropdown.Visible = false
		end)
	end
end)

local slidersFuture = {}
local sliderFutureAtivo

local function criarSliderFuture(
	parent,
	y,
	titulo,
	descricao,
	minimo,
	maximo,
	passo,
	getter,
	setter,
	formato,
	finalizar
)
	local card = criarCardFuture(
		parent,
		UDim2.new(0, 0, 0, y),
		UDim2.new(1, 0, 0, 70),
		titulo,
		descricao
	)

	local valorLabel = uiTexto(
		card,
		"",
		UDim2.new(1, -88, 0, 10),
		UDim2.new(0, 72, 0, 18),
		9,
		UI_TEXTO,
		Enum.Font.GothamBold
	)
	valorLabel.TextXAlignment = Enum.TextXAlignment.Right

	local trilho = uiNovo("Frame", {
		Position = UDim2.new(0, 16, 0, 51),
		Size = UDim2.new(1, -32, 0, 5),
		BackgroundColor3 = UI_BORDA,
		BorderSizePixel = 0,
		Active = true
	}, card)
	uiCanto(trilho, 5)

	local preenchimento = uiNovo("Frame", {
		Size = UDim2.new(0, 0, 1, 0),
		BackgroundColor3 = UI_ACENTO,
		BorderSizePixel = 0
	}, trilho)
	uiCanto(preenchimento, 3)

	local marcador = uiNovo("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0),
		Size = UDim2.new(0, 15, 0, 15),
		BackgroundColor3 = UI_ACENTO,
		BorderSizePixel = 0
	}, trilho)
	uiCanto(marcador, 15)
	uiBorda(marcador, UI_CARD, 0, 2)

	local function atualizarVisual()
		local valor = math.clamp(getter(), minimo, maximo)
		local alpha = (valor - minimo) / (maximo - minimo)
		preenchimento.Size = UDim2.new(alpha, 0, 1, 0)
		marcador.Position = UDim2.new(alpha, 0, 0.5, 0)
		valorLabel.Text = formato(valor)
	end

	local function definirPelaPosicao(x)
		local largura = math.max(trilho.AbsoluteSize.X, 1)
		local alpha = math.clamp(
			(x - trilho.AbsolutePosition.X) / largura,
			0,
			1
		)
		local bruto = minimo + (maximo - minimo) * alpha
		local valor = math.floor(bruto / passo + 0.5) * passo
		setter(math.clamp(valor, minimo, maximo))
		atualizarVisual()
	end

	trilho.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			sliderFutureAtivo = {
				mover = definirPelaPosicao,
				finalizar = finalizar
			}
			definirPelaPosicao(input.Position.X)
		end
	end)

	table.insert(slidersFuture, atualizarVisual)
	atualizarVisual()
	return card
end

conectarPersistente(UserInputService.InputChanged, function(input)
	if sliderFutureAtivo
		and (
			input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch
		) then
		sliderFutureAtivo.mover(input.Position.X)
	end
end)

conectarPersistente(UserInputService.InputEnded, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		if sliderFutureAtivo and sliderFutureAtivo.finalizar then
			sliderFutureAtivo.finalizar()
		end
		sliderFutureAtivo = nil
	end
end)

local function aplicarAjusteMovimento(nomeAjuste, aplicarValor)
	local agora = os.clock()
	if agora - ultimoComandoAjuste < TEMPORIZACAO.debounceComando then
		return false
	end
	ultimoComandoAjuste = agora
	aplicarValor()

	if autoWinAtivo and reiniciarAoAlterarAjuste then
		cancelarTweenAutoWin()
		autoWinAtivo = false
		geracaoAutoWin = geracaoAutoWin + 1
		local geracaoDoAjuste = geracaoAutoWin
		definirStatus(nomeAjuste .. " aplicado. Reiniciando a rota")

		task.delay(TEMPORIZACAO.trocaFase, function()
			if geracaoAutoWin == geracaoDoAjuste
				and not autoWinAtivo then
				iniciarLoop()
			end
		end)
	else
		definirStatus(nomeAjuste .. " aplicado")
	end

	return true
end

criarSliderFuture(
	MovementPage,
	0,
	"VELOCIDADE",
	"Arraste a bolinha para controlar a velocidade",
	100,
	1600,
	25,
	function() return velocidade end,
	function(valor) velocidade = valor end,
	function(valor) return string.format("%d", valor) end,
	function()
		aplicarAjusteMovimento("VELOCIDADE", function() end)
	end
)

criarSliderFuture(
	MovementPage,
	82,
	"ALTURA",
	"Arraste para ajustar a altura sobre os pontos",
	0,
	30,
	1,
	function() return alturaExtra end,
	function(valor) alturaExtra = valor end,
	function(valor) return string.format("%d", valor) end,
	function()
		aplicarAjusteMovimento("ALTURA", function() end)
	end
)

criarSliderFuture(
	MovementPage,
	164,
	"PAUSA ENTRE PONTOS",
	"Arraste para controlar o intervalo do movimento",
	0,
	0.5,
	0.01,
	function() return pausaEntrePontos end,
	function(valor) pausaEntrePontos = valor end,
	function(valor) return string.format("%.2fs", valor) end,
	function()
		aplicarAjusteMovimento("PAUSA ENTRE PONTOS", function() end)
	end
)

local function criarToggleFuture(parent, y, titulo, descricao, getter, callback)
	local card = criarCardFuture(
		parent,
		UDim2.new(0, 0, 0, y),
		UDim2.new(1, 0, 0, 72),
		titulo,
		descricao
	)

	local toggle = uiNovo("TextButton", {
		Position = UDim2.new(1, -64, 0, 22),
		Size = UDim2.new(0, 48, 0, 26),
		BackgroundColor3 = UI_PAINEL,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = ""
	}, card)
	uiCanto(toggle, 14)
	local toggleStroke = uiBorda(toggle, UI_BORDA, 0.1, 1)

	local knob = uiNovo("Frame", {
		Position = UDim2.new(0, 4, 0.5, -9),
		Size = UDim2.new(0, 18, 0, 18),
		BackgroundColor3 = UI_TEXTO_FRACO,
		BorderSizePixel = 0
	}, toggle)
	uiCanto(knob, 18)

	local function atualizar()
		local ativo = getter()

		uiTween(toggle, 0.18, {
			BackgroundColor3 = ativo and UI_ACENTO or UI_PAINEL
		})
		uiTween(knob, 0.18, {
			Position = ativo
				and UDim2.new(1, -22, 0.5, -9)
				or UDim2.new(0, 4, 0.5, -9),
			BackgroundColor3 = ativo and UI_PRETO or UI_TEXTO_FRACO
		})
		toggleStroke.Color = ativo and UI_ACENTO or UI_BORDA
	end

	toggle.MouseButton1Click:Connect(function()
		callback(not getter())
		atualizar()
	end)

	table.insert(atualizadoresFuturistas, atualizar)
	atualizar()
	return card
end

local function criarCheckboxFuture(
	parent,
	y,
	titulo,
	descricao,
	getter,
	callback
)
	local card = criarCardFuture(
		parent,
		UDim2.new(0, 0, 0, y),
		UDim2.new(1, 0, 0, 64),
		titulo,
		descricao
	)

	local caixa = uiNovo("TextButton", {
		Position = UDim2.new(1, -50, 0, 20),
		Size = UDim2.new(0, 28, 0, 28),
		BackgroundColor3 = UI_PAINEL,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = "",
		TextColor3 = UI_PRETO,
		TextSize = 13,
		Font = Enum.Font.GothamBlack
	}, card)
	uiCanto(caixa, 7)
	local stroke = uiBorda(caixa, UI_BORDA, 0.1, 1)

	local function atualizar()
		local ativo = getter()

		caixa.Text = ativo and "X" or ""
		uiTween(caixa, 0.16, {
			BackgroundColor3 = ativo and UI_ACENTO or UI_PAINEL,
			TextColor3 = ativo and UI_PRETO or UI_TEXTO_FRACO
		})
		stroke.Color = ativo and UI_ACENTO or UI_BORDA
	end

	caixa.MouseButton1Click:Connect(function()
		callback(not getter())
		atualizar()
	end)

	table.insert(atualizadoresFuturistas, atualizar)
	atualizar()
	return card
end

local function criarSelectFuture(
	parent,
	y,
	titulo,
	descricao,
	opcoes,
	getter,
	callback
)
	local card = criarCardFuture(
		parent,
		UDim2.new(0, 0, 0, y),
		UDim2.new(1, 0, 0, 82),
		titulo,
		descricao
	)

	local seletor = uiNovo("TextButton", {
		Position = UDim2.new(0, 16, 0, 45),
		Size = UDim2.new(1, -32, 0, 28),
		BackgroundColor3 = UI_PAINEL,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		Text = "",
		ZIndex = 71
	}, card)
	uiCanto(seletor, 7)
	local seletorStroke = uiBorda(seletor, UI_BORDA, 0.16, 1)

	local valorTexto = uiTexto(
		seletor,
		"",
		UDim2.new(0, 12, 0, 0),
		UDim2.new(1, -44, 1, 0),
		9,
		UI_TEXTO,
		Enum.Font.GothamBold
	)
	valorTexto.ZIndex = 72

	local seta = uiTexto(
		seletor,
		"v",
		UDim2.new(1, -32, 0, 0),
		UDim2.new(0, 22, 1, 0),
		10,
		UI_TEXTO_FRACO,
		Enum.Font.GothamBold
	)
	seta.TextXAlignment = Enum.TextXAlignment.Center
	seta.ZIndex = 72

	local menu = uiNovo("Frame", {
		Position = UDim2.new(0, 16, 0, 78),
		Size = UDim2.new(1, -32, 0, 0),
		BackgroundColor3 = UI_PAINEL,
		BorderSizePixel = 0,
		Visible = false,
		ClipsDescendants = true,
		ZIndex = 80
	}, card)
	uiCanto(menu, 8)
	uiBorda(menu, UI_BORDA_FORTE, 0.08, 1)

	uiNovo("UIListLayout", {
		SortOrder = Enum.SortOrder.LayoutOrder,
		Padding = UDim.new(0, 2)
	}, menu)

	local menuAberto = false
	local botoesOpcoes = {}
	local alturaMenu = #opcoes * 30 + math.max(0, #opcoes - 1) * 2

	local function fecharMenu()
		menuAberto = false
		seta.Text = "v"
		seletorStroke.Color = UI_BORDA
		uiTween(menu, 0.14, { Size = UDim2.new(1, -32, 0, 0) })
		task.delay(animacoesAtivas and 0.14 or 0, function()
			if not menuAberto then
				menu.Visible = false
			end
		end)
	end

	for indice, opcao in ipairs(opcoes) do
		local botaoOpcao = uiNovo("TextButton", {
			Size = UDim2.new(1, 0, 0, 30),
			BackgroundColor3 = UI_PAINEL,
			BorderSizePixel = 0,
			AutoButtonColor = false,
			Text = opcao,
			TextColor3 = UI_TEXTO_FRACO,
			TextSize = 9,
			Font = Enum.Font.GothamMedium,
			TextXAlignment = Enum.TextXAlignment.Left,
			LayoutOrder = indice,
			ZIndex = 81
		}, menu)
		uiNovo("UIPadding", {
			PaddingLeft = UDim.new(0, 12)
		}, botaoOpcao)

		botaoOpcao.MouseButton1Click:Connect(function()
			callback(opcao)
			fecharMenu()
		end)

		table.insert(botoesOpcoes, {
			botao = botaoOpcao,
			valor = opcao
		})
	end

	local function atualizar()
		local selecionado = getter()
		valorTexto.Text = selecionado
		seletorStroke.Color = menuAberto and UI_ACENTO or UI_BORDA

		for _, dados in ipairs(botoesOpcoes) do
			local ativo = dados.valor == selecionado
			dados.botao.BackgroundColor3 = ativo and UI_CARD_HOVER or UI_PAINEL
			dados.botao.TextColor3 = ativo and UI_ACENTO or UI_TEXTO_FRACO
		end
	end

	seletor.MouseButton1Click:Connect(function()
		menuAberto = not menuAberto
		seta.Text = menuAberto and "^" or "v"
		seletorStroke.Color = menuAberto and UI_ACENTO or UI_BORDA

		if menuAberto then
			menu.Visible = true
			menu.Size = UDim2.new(1, -32, 0, 0)
			uiTween(menu, 0.18, {
				Size = UDim2.new(1, -32, 0, alturaMenu)
			})
		else
			fecharMenu()
		end
	end)

	table.insert(atualizadoresFuturistas, atualizar)
	atualizar()
	return card
end

criarCheckboxFuture(
	MovementPage,
	246,
	"APLICAR IMEDIATAMENTE",
	"Reinicia pela Fase 1 quando um ajuste for alterado",
	function() return reiniciarAoAlterarAjuste end,
	function(ativo)
		reiniciarAoAlterarAjuste = ativo
		definirStatus(
			ativo
				and "Ajustes serao aplicados reiniciando a rota"
				or "Ajustes serao aplicados no proximo ponto"
		)
	end
)

criarToggleFuture(
	ProtectionPage,
	322,
	"GOD MODE",
	"Mantem vida, fisica e protecoes ativas durante a rota",
	function() return godModeAtivo end,
	function(ativo)
		godModeAtivo = ativo
		if ativo then
			aplicarDefesas()
			definirStatus("God Mode ativado")
		else
			removerDefesas()
			definirStatus("God Mode desativado")
		end
	end
)

local ProtectionInfo = criarCardFuture(
	ProtectionPage,
	UDim2.new(0, 0, 0, 406),
	UDim2.new(1, 0, 0, 144),
	"MONITOR DE PROTECAO",
	"Leitura em tempo real dos sistemas usados pelo script"
)

local MonitorHealth = uiTexto(
	ProtectionInfo,
	"VIDA",
	UDim2.new(0, 16, 0, 54),
	UDim2.new(0, 130, 0, 18),
	9,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)
local MonitorHealthValue = uiTexto(
	ProtectionInfo,
	"AGUARDANDO",
	UDim2.new(1, -160, 0, 54),
	UDim2.new(0, 144, 0, 18),
	9,
	UI_TEXTO,
	Enum.Font.GothamBold
)
MonitorHealthValue.TextXAlignment = Enum.TextXAlignment.Right

uiTexto(
	ProtectionInfo,
	"CAN TOUCH",
	UDim2.new(0, 16, 0, 82),
	UDim2.new(0, 130, 0, 18),
	9,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)
local MonitorTouchValue = uiTexto(
	ProtectionInfo,
	"NATIVO",
	UDim2.new(1, -160, 0, 82),
	UDim2.new(0, 144, 0, 18),
	9,
	UI_TEXTO,
	Enum.Font.GothamBold
)
MonitorTouchValue.TextXAlignment = Enum.TextXAlignment.Right

uiTexto(
	ProtectionInfo,
	"MOVIMENTO",
	UDim2.new(0, 16, 0, 110),
	UDim2.new(0, 130, 0, 18),
	9,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)
local MonitorMoveValue = uiTexto(
	ProtectionInfo,
	"PARADO",
	UDim2.new(1, -160, 0, 110),
	UDim2.new(0, 144, 0, 18),
	9,
	UI_TEXTO,
	Enum.Font.GothamBold
)
MonitorMoveValue.TextXAlignment = Enum.TextXAlignment.Right

local ProtectionAction = criarBotaoFuture(
	ProtectionPage,
	"REAPLICAR PROTECOES",
	UDim2.new(0, 0, 0, 562),
	UDim2.new(1, 0, 0, 38),
	false
)

criarSelectFuture(
	InterfacePage,
	614,
	"TEMA DA INTERFACE",
	"Escolha a cor de destaque do LIMA SCRIPT",
	{ "LIMA ICE", "MONO", "STEEL" },
	function() return temaVisualAtual end,
	function(nomeTema)
		if aplicarTemaVisual(nomeTema) then
			definirStatus("Tema " .. nomeTema .. " aplicado")
		end
	end
)

criarToggleFuture(
	InterfacePage,
	708,
	"ANIMACOES DA GUI",
	"Ativa transicoes, fades, hovers e movimentos do painel",
	function() return animacoesAtivas end,
	function(ativo)
		animacoesAtivas = ativo
		definirStatus(
			ativo and "Animacoes ativadas" or "Animacoes desativadas"
		)
	end
)

criarSliderFuture(
	InterfacePage,
	792,
	"ESCALA DA INTERFACE",
	"Ajusta o tamanho geral sem perder compatibilidade mobile",
	0.75,
	1.15,
	0.05,
	function() return escalaManual end,
	function(valor)
		escalaManual = valor
		atualizarEscalaFuturista()
	end,
	function(valor) return string.format("%d%%", valor * 100) end
)

criarCheckboxFuture(
	InterfacePage,
	874,
	"SOMBRA DA JANELA",
	"Exibe profundidade ao redor do painel principal",
	function() return sombrasAtivas end,
	function(ativo)
		sombrasAtivas = ativo
		Glow.Visible = ativo and Main.Visible
		if ativo then
			Glow.BackgroundTransparency = 0.42
		end
		definirStatus(
			ativo and "Sombra ativada" or "Sombra desativada"
		)
	end
)

local ResetUi = criarBotaoFuture(
	InterfacePage,
	"RESTAURAR INTERFACE",
	UDim2.new(0, 0, 0, 950),
	UDim2.new(1, 0, 0, 38),
	false
)

local ShortcutHint = uiTexto(
	InterfacePage,
	"ATALHO PARA OCULTAR: RIGHTSHIFT",
	UDim2.new(0, 0, 0, 994),
	UDim2.new(1, 0, 0, 14),
	8,
	UI_TEXTO_FRACO,
	Enum.Font.GothamBold
)
ShortcutHint.TextXAlignment = Enum.TextXAlignment.Center

local function alternarLoopFuture()
	local agora = os.clock()
	if agora - ultimoComandoAutoWin < TEMPORIZACAO.debounceComando then
		return
	end
	ultimoComandoAutoWin = agora

	if autoWinAtivo then
		pararLoop("Loop parado")
	else
		iniciarLoop()
	end
end

StartFuture.MouseButton1Click:Connect(alternarLoopFuture)
RouteStart.MouseButton1Click:Connect(alternarLoopFuture)
SaveStart.MouseButton1Click:Connect(function()
	local agora = os.clock()
	if agora - ultimoComandoManual < TEMPORIZACAO.debounceComando then
		return
	end
	ultimoComandoManual = agora
	usarPosicaoAtualComoInicio()
end)

ProtectionAction.MouseButton1Click:Connect(function()
	if godModeAtivo then
		aplicarDefesas()
		definirStatus("Protecoes reaplicadas")
	else
		definirStatus("Ative o God Mode para usar as protecoes")
	end
end)

ResetUi.MouseButton1Click:Connect(function()
	animacoesAtivas = true
	sombrasAtivas = true
	escalaManual = 1
	Main.Position = UDim2.new(0.5, 0, 0.5, 0)
	Glow.Position = UDim2.new(0.5, 0, 0.5, 7)
	Glow.Visible = Main.Visible
	Glow.BackgroundTransparency = 0.42
	atualizarEscalaFuturista()
	aplicarTemaVisual("LIMA ICE")

	for _, atualizar in ipairs(slidersFuture) do
		atualizar()
	end

	definirStatus("Interface restaurada")
end)

local function definirSeMudou(objeto, propriedade, valor)
	if objeto[propriedade] ~= valor then
		objeto[propriedade] = valor
	end
end

local function atualizarFuture()
	local rota = bancoDeFases[faseSelecionada]
	totalPontos = rota
		and (#rota.circuito + #rota.vitorias)
		or 0

	definirSeMudou(HeroStatus, "Text", statusAtual)
	definirSeMudou(
		HeroRoute,
		"Text",
		"Fase 1  /  " .. faseSelecionada
	)
	definirSeMudou(StatPhaseValue, "Text", faseSelecionada)
	definirSeMudou(
		StatProgressValue,
		"Text",
		pontoAtual .. " / " .. totalPontos
	)
	definirSeMudou(
		StatCycleValue,
		"Text",
		string.format("%02d", cicloAtual)
	)
	definirSeMudou(
		SidebarPhase,
		"Text",
		faseSelecionada .. " selecionada"
	)
	definirSeMudou(PhaseSelectFuture, "Text", faseSelecionada)
	local textoLoop = autoWinAtivo and "PARAR" or "INICIAR"
	definirSeMudou(StartFuture, "Text", textoLoop)
	definirSeMudou(
		RouteStart,
		"Text",
		autoWinAtivo and "PARAR LOOP" or "INICIAR LOOP"
	)

	definirSeMudou(
		StatusDot,
		"BackgroundColor3",
		autoWinAtivo and UI_ACENTO or UI_TEXTO_FRACO
	)
	definirSeMudou(
		OnlineBadgeDot,
		"BackgroundColor3",
		autoWinAtivo and UI_ACENTO or UI_TEXTO_FRACO
	)
	definirSeMudou(
		OnlineBadgeText,
		"Text",
		autoWinAtivo and "ATIVO" or "PRONTO"
	)

	for _, atualizar in ipairs(atualizadoresFuturistas) do
		atualizar()
	end
end

atualizarInterface = atualizarFuture

task.spawn(function()
	while FutureGui.Parent do
		local character = player.Character
		local humanoid = character
			and character:FindFirstChildOfClass("Humanoid")

		if humanoid then
			definirSeMudou(MonitorHealthValue, "Text", string.format(
				"%d / %d",
				math.max(0, math.floor(humanoid.Health)),
				math.floor(humanoid.MaxHealth)
			))
		else
			definirSeMudou(MonitorHealthValue, "Text", "AGUARDANDO")
		end

		definirSeMudou(
			MonitorTouchValue,
			"Text",
			godModeAtivo and "PROTEGIDO" or "NATIVO"
		)
		definirSeMudou(
			MonitorMoveValue,
			"Text",
			seMovendo and "EM MOVIMENTO" or estadoAutoWin
		)
		task.wait(TEMPORIZACAO.monitorInterface)
	end
end)

local function minimizarFuture()
	if interfaceMinimizada then return end
	interfaceMinimizada = true
	menuFasesAberto = false
	PhaseDropdown.Visible = false

	uiTween(MainScale, 0.18, { Scale = MainScale.Scale * 0.9 })
	uiTween(Main, 0.18, { BackgroundTransparency = 1 })
	uiTween(Glow, 0.18, { BackgroundTransparency = 1 })

	task.delay(animacoesAtivas and 0.18 or 0, function()
		Main.Visible = false
		Glow.Visible = false
		OpenButton.Visible = true
		OpenScale.Scale = 0.72
		uiTween(OpenScale, 0.22, { Scale = 1 })
	end)
end

local function abrirFuture()
	if not interfaceMinimizada then return end
	interfaceMinimizada = false
	OpenButton.Visible = false
	Main.Visible = true
	Glow.Visible = sombrasAtivas
	Main.BackgroundTransparency = 1
	Glow.BackgroundTransparency = 1
	atualizarEscalaFuturista()
	local escalaFinal = MainScale.Scale
	MainScale.Scale = escalaFinal * 0.9
	uiTween(MainScale, 0.24, { Scale = escalaFinal })
	uiTween(Main, 0.2, { BackgroundTransparency = 0 })
	if sombrasAtivas then
		uiTween(Glow, 0.22, { BackgroundTransparency = 0.42 })
	end
end

Minimize.MouseButton1Click:Connect(minimizarFuture)
Hide.MouseButton1Click:Connect(minimizarFuture)

local openArrastando = false
local openMoveu = false
local openInicio
local openPosicao

OpenButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		openArrastando = true
		openMoveu = false
		openInicio = input.Position
		openPosicao = OpenButton.AbsolutePosition
	end
end)

conectarPersistente(UserInputService.InputChanged, function(input)
	if openArrastando
		and (
			input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch
		) then
		local delta = input.Position - openInicio
		if delta.Magnitude > 4 then openMoveu = true end

		local camera = workspace.CurrentCamera
		local viewport = camera and camera.ViewportSize or Vector2.new(800, 600)
		local x = math.clamp(
			openPosicao.X + delta.X,
			8,
			viewport.X - OpenButton.AbsoluteSize.X - 8
		)
		local y = math.clamp(
			openPosicao.Y + delta.Y,
			8,
			viewport.Y - OpenButton.AbsoluteSize.Y - 8
		)

		OpenButton.AnchorPoint = Vector2.new(0, 0)
		OpenButton.Position = UDim2.fromOffset(x, y)
	end
end)

conectarPersistente(UserInputService.InputEnded, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		if openArrastando and not openMoveu then
			abrirFuture()
		end
		openArrastando = false
	end
end)

local painelArrastando = false
local painelInicio
local painelPosicao

Topbar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		painelArrastando = true
		painelInicio = input.Position
		painelPosicao = Main.Position
	end
end)

conectarPersistente(UserInputService.InputChanged, function(input)
	if painelArrastando
		and (
			input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch
		) then
		local delta = input.Position - painelInicio
		Main.Position = UDim2.new(
			painelPosicao.X.Scale,
			painelPosicao.X.Offset + delta.X,
			painelPosicao.Y.Scale,
			painelPosicao.Y.Offset + delta.Y
		)
		Glow.Position = UDim2.new(
			Main.Position.X.Scale,
			Main.Position.X.Offset,
			Main.Position.Y.Scale,
			Main.Position.Y.Offset + 7
		)
	end
end)

conectarPersistente(UserInputService.InputEnded, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		painelArrastando = false
	end
end)

conectarPersistente(UserInputService.InputBegan, function(input, processado)
	if not processado and input.KeyCode == Enum.KeyCode.RightShift then
		if interfaceMinimizada then
			abrirFuture()
		else
			minimizarFuture()
		end
	end
end)

paginaAtual = ""
mostrarPagina("Principal")
atualizarInterface()
definirStatus("Pronto para iniciar na Fase 1")

Main.BackgroundTransparency = 1
Glow.BackgroundTransparency = 1
local escalaEntrada = MainScale.Scale
MainScale.Scale = escalaEntrada * 0.88
uiTween(MainScale, 0.38, { Scale = escalaEntrada })
uiTween(Main, 0.28, { BackgroundTransparency = 0 })
uiTween(Glow, 0.35, { BackgroundTransparency = 0.42 })

LIMA_ENV.LIMA_SCRIPT_UNLOAD = function()
	cancelarTweenAutoWin()
	autoWinAtivo = false
	geracaoAutoWin = geracaoAutoWin + 1
	godModeAtivo = false
	seMovendo = false
	tarefaAutoWinExecutando = false
	estadoAutoWin = "PARADO"
	desconectarDefesas()
	restaurarToque(player.Character)

	for _, conexao in ipairs(conexoesPersistentes) do
		pcall(function()
			conexao:Disconnect()
		end)
	end
	table.clear(conexoesPersistentes)

	if FutureGui and FutureGui.Parent then
		FutureGui:Destroy()
	end

	LIMA_ENV.LIMA_SCRIPT_UNLOAD = nil
end
