-- Hypothetical mouse-input prototype. F1 toggle, F2 destroy, hold U or either side button.
-- Requires a host-supplied mousemoverel(dx, dy); no direct camera writes.
-- Optional host adapters: iskeydown(VK) or iskeypressed(VK).
-- Side buttons require this adapter: VK_XBUTTON1=0x05, VK_XBUTTON2=0x06.
-- Camera/mouse-origin, hitscan, perfect reflections, at most two bounces.
-- The finite surface search finds the best sampled route, not a global optimum.
-- Mouse movement is allowed only while a live raycast confirms a target hit.
-- Multiple live body points, moving-plane refresh, and small-angle hit probes.
-- Gated by Controllers.FighterController.LocalFighter.EquippedItem.

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local GuiService = game:GetService("GuiService")
local CollectionService = game:GetService("CollectionService")

local CONFIG = {
    RANGE = 2048,
    TEAM_CHECK = true,
    SEARCH_INTERVAL = 0.025,
    MAX_PLANES = 48,
    NEARBY_RADIUS = 200,
    MAX_NEARBY_PARTS = 256,
    ORIGIN_SAMPLES = 88,
    TARGET_SAMPLES = 56,
    MAX_AIM_POINTS = 12,
    SEARCH_TIME_LIMIT = 0.35,
    FRAME_SEARCH_BUDGET = 0.002,
    ROBUSTNESS_ANGLE = 0.0008, -- Small aim perturbations; never a hit-probability estimate.
    PREDICTION_SECONDS = 0.025, -- Input-lag lead only; not projectile-flight prediction.
    MAX_LEAD_STUDS = 0.55,
    FAST_PLANE_TESTS = 4,
    SMOOTH_SPEED = 160,
    MOUSE_GAIN = 1, -- Host/game sensitivity varies; tune this if needed.
    MAX_PIXELS_PER_SECOND = 40000,
    DEADZONE_PIXELS = 1,
    PATH_HYSTERESIS = 0.12,
    OFFSET = 0.02,
}

local moveMouse = mousemoverel
local rawReaders = {}
if type(iskeydown) == "function" then
    rawReaders[#rawReaders + 1] = { name = "iskeydown", read = iskeydown }
end
if type(iskeypressed) == "function" and iskeypressed ~= iskeydown then
    rawReaders[#rawReaders + 1] = { name = "iskeypressed", read = iskeypressed }
end
if type(moveMouse) ~= "function" then
    warn("Ricochet: hypothetical host must supply mousemoverel(dx, dy).")
    return
end

local player = Players.LocalPlayer
if not player then return end

local enabled, stopped, holding = true, false, false
local lockedTarget, route
local generation, nextSearch, searching = 0, 0, false
local singleCursor, pairCursor = 0, 0
local surfaceCache, lastGoodRoute, lastGoodTarget
local fastCursor = 0
local carry = Vector2.zero
local connections, segments = {}, {}
local activationInputs = {}
local windowFocused = true
local FighterController
local activeEnergyItem

-- The supplied reference loads this controller from PlayerScripts.Controllers.
-- Load outside the render callback; missing/failed state leaves assistance off.
task.defer(function()
    local scripts = player:WaitForChild("PlayerScripts", 30)
    local controllers = scripts and scripts:WaitForChild("Controllers", 30)
    local module = controllers and controllers:WaitForChild("FighterController", 30)
    if stopped then return end
    if not module then
        warn("Ricochet: FighterController unavailable; Energy Rifle assistance remains off.")
        return
    end
    local ok, controller = pcall(require, module)
    if stopped then return end
    if ok then
        FighterController = controller
    else
        warn("Ricochet: could not read FighterController; assistance remains off: " .. tostring(controller))
    end
end)

local function equippedEnergyItem()
    if not FighterController then return nil end
    local ok, item = pcall(function()
        local fighter = FighterController.LocalFighter
        local item = fighter and fighter.EquippedItem
        if not item then return nil end
        -- WeaponPolicy is external to the reference. Use its item's canonical Name,
        -- with metadata fallbacks only when the primary name is unavailable.
        local name = item.Name
        if type(name) ~= "string" then
            local info = item.Info
            name = type(info) == "table" and info.Name or nil
        end
        if type(name) ~= "string" then
            local data = item.Data
            name = type(data) == "table" and data.Name or nil
        end
        if name == "Energy Rifle" then return item end
        return nil
    end)
    return ok and item or nil
end

local function weaponReady()
    return not stopped and enabled and activeEnergyItem ~= nil
        and equippedEnergyItem() == activeEnergyItem
end

local rawKeyWarningShown = false
if #rawReaders == 0 then
    rawKeyWarningShown = true
    warn("Ricochet: no raw side-button reader found (iskeydown / iskeypressed). "
        .. "U works; side buttons require a host API or mouse-software remapping to U.")
else
    for _, reader in ipairs(rawReaders) do
        print("Ricochet: trying side-button reader " .. reader.name .. " with VK 0x05 / 0x06.")
    end
end

local folder = Instance.new("Folder")
folder.Name = "ReezaRicochetMousePreview"
folder.Parent = workspace

for i = 1, 3 do
    local a, b = Instance.new("Attachment"), Instance.new("Attachment")
    a.Parent, b.Parent = workspace.Terrain, workspace.Terrain
    local beam = Instance.new("Beam")
    beam.Attachment0, beam.Attachment1 = a, b
    beam.Width0, beam.Width1 = 0.025, 0.025
    beam.FaceCamera, beam.LightEmission = true, 1
    beam.Transparency = NumberSequence.new(0.15)
    beam.Segments, beam.Enabled = 1, false
    beam.Parent = folder
    segments[i] = { a = a, b = b, beam = beam }
end

local function hide()
    for _, segment in ipairs(segments) do segment.beam.Enabled = false end
end

local function clearAimState()
    generation = generation + 1
    holding, lockedTarget, route = false, nil, nil
    carry, nextSearch = Vector2.zero, 0
    singleCursor, pairCursor = 0, 0
    surfaceCache, lastGoodRoute, lastGoodTarget = nil, nil, nil
    fastCursor = 0
end

local function reset()
    clearAimState()
    activationInputs = {}
end

local function rootOf(model)
    if not model or not model:IsDescendantOf(workspace) then return nil end
    local humanoid = model:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return nil end
    return model:FindFirstChild("HumanoidRootPart")
        or model:FindFirstChild("UpperTorso") or model:FindFirstChild("Torso")
end

local function eligible(model)
    if not rootOf(model) or model == player.Character then return false end
    local other = Players:GetPlayerFromCharacter(model)
    return not (other and CONFIG.TEAM_CHECK and not other.Neutral
        and not player.Neutral and other.Team == player.Team)
end

local function targets()
    local list, seen = {}, {}
    local function add(model)
        if model and not seen[model] and eligible(model) then
            seen[model] = true
            list[#list + 1] = model
        end
    end
    for _, other in ipairs(Players:GetPlayers()) do add(other.Character) end
    for _, model in ipairs(CollectionService:GetTagged("RicochetTarget")) do
        if model:IsA("Model") then add(model) end
    end
    return list
end

local function chooseTarget(camera)
    local localRoot = rootOf(player.Character)
    local origin = localRoot and localRoot.Position or camera.CFrame.Position
    local best, bestDistance = nil, math.huge
    for _, model in ipairs(targets()) do
        local position = rootOf(model).Position
        local distance = (position - origin).Magnitude
        if distance <= CONFIG.RANGE and distance < bestDistance then
            best, bestDistance = model, distance
        end
    end
    return best
end

local function makeParams(sample)
    local excluded = { folder }
    if player.Character then excluded[#excluded + 1] = player.Character end
    if sample then
        for _, other in ipairs(Players:GetPlayers()) do
            if other.Character then excluded[#excluded + 1] = other.Character end
        end
        for _, model in ipairs(CollectionService:GetTagged("RicochetTarget")) do
            excluded[#excluded + 1] = model
        end
    end
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = excluded
    params.IgnoreWater = true
    params.RespectCanCollide = sample
    return params
end

local function aimPoints(target)
    local points, seen = {}, {}
    local torso
    local function add(part, offset, bias)
        if part and part:IsA("BasePart") and #points < CONFIG.MAX_AIM_POINTS then
            points[#points + 1] = { part = part, offset = offset, bias = bias }
        end
    end
    for _, name in ipairs({ "UpperTorso", "Torso", "LowerTorso", "Head", "HumanoidRootPart" }) do
        local part = target:FindFirstChild(name)
        if part and part:IsA("BasePart") and not seen[part] then
            seen[part] = true
            add(part, Vector3.zero, name == "Head" and 0.04 or 0)
            if name == "UpperTorso" or name == "Torso" then torso = part end
        end
    end
    if torso then
        -- Stay inside the body instead of aiming at silhouette edges.
        local x, y = torso.Size.X * 0.28, torso.Size.Y * 0.28
        for _, offset in ipairs({ Vector3.new(x,0,0), Vector3.new(-x,0,0),
            Vector3.new(0,y,0), Vector3.new(0,-y,0),
            Vector3.new(x,y,0), Vector3.new(-x,y,0) }) do
            add(torso, offset, 0.04)
        end
    end
    for _, name in ipairs({ "LeftUpperLeg", "RightUpperLeg", "Left Leg", "Right Leg" }) do
        add(target:FindFirstChild(name), Vector3.zero, 0.08)
    end
    return points
end

local function pointPosition(target, point)
    if not point or not point.part or not point.part:IsDescendantOf(target) then return nil end
    return point.part.CFrame:PointToWorldSpace(point.offset)
end

local function reflect(direction, normal)
    return direction - 2 * direction:Dot(normal) * normal
end

local function mirror(point, plane)
    return point - 2 * (point - plane.point):Dot(plane.normal) * plane.normal
end

local function virtualDirection(origin, position, sequence)
    for i = #sequence, 1, -1 do position = mirror(position, sequence[i]) end
    local delta = position - origin
    if delta.Magnitude < 0.001 then return nil end
    return delta.Unit
end

local function plannedDirection(origin, position, sequence)
    for _, plane in ipairs(sequence) do
        if plane.localPoint and plane.part and plane.part:IsDescendantOf(workspace) then
            plane.point = plane.part.CFrame:PointToWorldSpace(plane.localPoint)
            plane.normal = plane.part.CFrame:VectorToWorldSpace(plane.localNormal).Unit
        end
    end
    -- Recompute after refreshing any moving surfaces.
    local initial = virtualDirection(origin, position, sequence)
    if not initial then return nil end
    local cursor, direction, length = origin, initial, 0
    for _, plane in ipairs(sequence) do
        local denominator = direction:Dot(plane.normal)
        if math.abs(denominator) < 0.00001 then return nil end
        local distance = (plane.point - cursor):Dot(plane.normal) / denominator
        if distance <= CONFIG.OFFSET then return nil end
        length = length + distance + CONFIG.OFFSET
        if length >= CONFIG.RANGE then return nil end
        local impact = cursor + direction * distance
        direction = reflect(direction, plane.normal).Unit
        cursor = impact + direction * CONFIG.OFFSET
    end
    local final = position - cursor
    if final.Magnitude < 0.001 or length + final.Magnitude > CONFIG.RANGE then return nil end
    if direction:Dot(final.Unit) < 0.9999 then return nil end
    return initial
end

local function nearSegment(point, a, b)
    local delta = b - a
    local squared = delta:Dot(delta)
    if squared < 0.000001 then return (point - a).Magnitude, 0 end
    local t = math.clamp((point - a):Dot(delta) / squared, 0, 1)
    return (point - (a + delta * t)).Magnitude, delta.Magnitude * t
end

local function humanoidAncestor(part)
    local ancestor = part.Parent
    while ancestor and ancestor ~= workspace do
        if ancestor:IsA("Model") and ancestor:FindFirstChildOfClass("Humanoid") then
            return ancestor
        end
        ancestor = ancestor.Parent
    end
end

local function trace(origin, direction, target, position, params)
    local points, remaining = { origin }, CONFIG.RANGE
    local miss, approachLength, length = math.huge, math.huge, 0
    local targetHit, approachBounces, minIncidence = false, 0, 1
    for segmentIndex = 1, 3 do
        local hit = workspace:Raycast(origin, direction * remaining, params)
        local endpoint = hit and hit.Position or origin + direction * remaining
        points[#points + 1] = endpoint
        if position then
            local distance, along = nearSegment(position, origin, endpoint)
            if distance < miss then
                miss, approachLength = distance, length + along
                approachBounces = segmentIndex - 1
            end
        end
        local traveled = (endpoint - origin).Magnitude
        length, remaining = length + traveled, remaining - traveled
        if hit and target and hit.Instance:IsDescendantOf(target) then
            targetHit, miss, approachLength = true, 0, length
            break
        end
        if not hit or remaining <= CONFIG.OFFSET or humanoidAncestor(hit.Instance) then break end
        minIncidence = math.min(minIncidence, math.abs(direction:Dot(hit.Normal)))
        direction = reflect(direction, hit.Normal).Unit
        origin = hit.Position + direction * CONFIG.OFFSET
        remaining, length = remaining - CONFIG.OFFSET, length + CONFIG.OFFSET
    end
    return { points = points, hit = targetHit, miss = miss, length = length,
        approachLength = approachLength, approachBounces = approachBounces,
        minIncidence = minIncidence }
end

local function collectPlanes(origin, position, params, token)
    local planes = {}
    local lastYield = os.clock()
    local function checkpoint()
        if not weaponReady() or (token and token ~= generation) then return false end
        if os.clock() - lastYield > CONFIG.FRAME_SEARCH_BUDGET then
            task.wait()
            lastYield = os.clock()
        end
        return weaponReady() and (not token or token == generation)
    end
    local function addPlane(point, normal, part)
        for _, plane in ipairs(planes) do
            if (plane.part == part or (plane.part.Anchored and part.Anchored))
                and math.abs(plane.normal:Dot(normal)) > 0.999
                and math.abs((point - plane.point):Dot(plane.normal)) < 0.05 then
                return
            end
        end
        local plane = { point = point, normal = normal, part = part }
        if part:IsA("BasePart") then
            plane.localPoint = part.CFrame:PointToObjectSpace(point)
            plane.localNormal = part.CFrame:VectorToObjectSpace(normal)
        end
        plane.cost = (mirror(position, plane) - origin).Magnitude
        if (origin - point):Dot(normal) * (position - point):Dot(normal) < 0 then
            plane.cost = plane.cost + 50
        end
        planes[#planes + 1] = plane
    end
    local function sample(from, direction)
        if direction.Magnitude < 0.001 then return end
        local hit = workspace:Raycast(from, direction.Unit * CONFIG.RANGE, params)
        if not hit then return end
        addPlane(hit.Position, hit.Normal, hit.Instance)
    end
    -- Enumerate exact faces of nearby block Parts; sparse rays miss narrow walls.
    local overlap = OverlapParams.new()
    overlap.FilterType = Enum.RaycastFilterType.Exclude
    overlap.FilterDescendantsInstances = params.FilterDescendantsInstances
    overlap.RespectCanCollide = true
    overlap.MaxParts = CONFIG.MAX_NEARBY_PARTS
    local seen = {}
    local axes = { Vector3.new(1,0,0), Vector3.new(0,1,0), Vector3.new(0,0,1) }
    local function blocksAt(center)
        for _, part in ipairs(workspace:GetPartBoundsInRadius(center, CONFIG.NEARBY_RADIUS, overlap)) do
            if not checkpoint() then return end
            if not seen[part] then
                seen[part] = true
                if part:IsA("Part") and part.Shape == Enum.PartType.Block then
                    for _, axis in ipairs(axes) do
                        local extent = part.Size.X * axis.X + part.Size.Y * axis.Y + part.Size.Z * axis.Z
                        for _, sign in ipairs({ -1, 1 }) do
                            local normal = part.CFrame:VectorToWorldSpace(axis * sign)
                            local point = part.CFrame:PointToWorldSpace(axis * (extent * sign / 2))
                            if math.max((origin - point):Dot(normal),
                                (position - point):Dot(normal)) > CONFIG.OFFSET then
                                addPlane(point, normal, part)
                            end
                        end
                    end
                end
            end
        end
    end
    blocksAt(origin)
    blocksAt(position)
    blocksAt((origin + position) / 2)
    sample(origin, position - origin)
    local function sphere(from, count)
        local golden = math.pi * (3 - math.sqrt(5))
        for i = 0, count - 1 do
            if not checkpoint() then return end
            local y = 1 - 2 * (i + 0.5) / count
            local radius, angle = math.sqrt(1 - y * y), i * golden
            sample(from, Vector3.new(math.cos(angle) * radius, y, math.sin(angle) * radius))
        end
    end
    sphere(origin, CONFIG.ORIGIN_SAMPLES)
    sphere(position, CONFIG.TARGET_SAMPLES)
    table.sort(planes, function(a, b) return a.cost < b.cost end)
    while #planes > CONFIG.MAX_PLANES do table.remove(planes) end
    return planes
end

local function pointer(camera)
    if UIS.MouseBehavior == Enum.MouseBehavior.LockCenter then
        return camera.ViewportSize / 2
    end
    local inset = GuiService:GetGuiInset()
    return UIS:GetMouseLocation() - inset
end

local function nativeDirection(camera)
    local at = pointer(camera)
    return camera:ViewportPointToRay(at.X, at.Y).Direction.Unit
end

local function aimError(camera, direction)
    if UIS.MouseBehavior == Enum.MouseBehavior.LockCenter then
        -- Angular error also works for routes outside the viewport or behind us.
        local localDirection = camera.CFrame:VectorToObjectSpace(direction)
        local yaw = math.atan2(localDirection.X, -localDirection.Z)
        local pitch = math.atan2(-localDirection.Y,
            math.sqrt(localDirection.X * localDirection.X + localDirection.Z * localDirection.Z))
        local focal = camera.ViewportSize.Y / (2 * math.tan(math.rad(camera.FieldOfView) / 2))
        return Vector2.new(yaw, pitch) * focal
    end
    local projected, visible = camera:WorldToViewportPoint(camera.CFrame.Position + direction * 100)
    if not visible or projected.Z <= 0 then return nil end
    return Vector2.new(projected.X, projected.Y) - pointer(camera)
end

local function evaluate(camera, origin, position, target, sequence, params, reference, goal)
    local direction = plannedDirection(origin, position, sequence)
    if not direction then return nil end
    if not aimError(camera, direction) then return nil end
    local result = trace(origin, direction, target, position, params)
    -- Reject every miss, including close ricochets and blocked direct shots.
    if not result.hit then return nil end
    local angle = math.acos(math.clamp(direction:Dot(reference), -1, 1))
    result.score = result.length * 0.001 + angle * 0.05
        + (#result.points - 2) * 0.08 + (1 - result.minIncidence) * 0.2
        + (goal and goal.bias or 0)
    result.direction, result.sequence, result.goal = direction, sequence, goal
    return result
end

local function evaluateGoal(camera, target, sequence, goal, params, reference)
    local position = pointPosition(target, goal)
    if not position then return nil end
    -- Only accept lead if its actual current-world ray still hits the target.
    -- Otherwise fall back to the unpredicted body point immediately.
    local velocity = goal.part.AssemblyLinearVelocity or Vector3.zero
    local lead = velocity * CONFIG.PREDICTION_SECONDS
    local maximum = math.min(CONFIG.MAX_LEAD_STUDS, goal.part.Size.Magnitude * 0.2)
    if lead.Magnitude > maximum then lead = lead.Unit * maximum end
    if lead.Magnitude > 0.01 then
        local predicted = evaluate(camera, camera.CFrame.Position, position + lead,
            target, sequence, params, reference, goal)
        if predicted then
            predicted.predicted = true
            return predicted
        end
    end
    return evaluate(camera, camera.CFrame.Position, position, target, sequence,
        params, reference, goal)
end

local function refreshRoute(camera, target, candidate, params, reference, rescue)
    if not candidate then return nil end
    local result = evaluateGoal(camera, target, candidate.sequence, candidate.goal, params, reference)
    if result or not rescue then return result end
    -- Keep the wall sequence but try exposed body points before discarding it.
    for _, goal in ipairs(aimPoints(target)) do
        result = evaluateGoal(camera, target, candidate.sequence, goal, params, reference)
        if result then return result end
    end
    return nil
end

local function gradeRoute(camera, target, candidate, params)
    local direction = candidate.direction
    local axis = math.abs(direction.Y) < 0.95 and Vector3.new(0,1,0) or Vector3.new(1,0,0)
    local right = direction:Cross(axis).Unit
    local up = right:Cross(direction).Unit
    local successes = 0
    for _, offset in ipairs({right, right * -1, up, up * -1}) do
        local perturbed = (direction + offset * CONFIG.ROBUSTNESS_ANGLE).Unit
        if trace(camera.CFrame.Position, perturbed, target, nil, params).hit then
            successes = successes + 1
        end
    end
    candidate.robustness = successes
    candidate.score = candidate.score + (4 - successes) * 0.18
    return candidate
end

local function better(a, b)
    if not a then return false end
    if not b then return true end
    if a.hit ~= b.hit then return a.hit end
    return a.score < b.score
end

local function fastAcquire(camera, target)
    if not weaponReady() then return nil end
    local params, reference = makeParams(false), nativeDirection(camera)
    local prior = route or (lastGoodTarget == target and lastGoodRoute)
    local current = refreshRoute(camera, target, prior, params, reference, false)
    if current and #current.sequence == 0 then return current end
    local goals = aimPoints(target)
    -- Direct exposure is checked in the render loop, not behind a search coroutine.
    for _, goal in ipairs(goals) do
        local direct = evaluateGoal(camera, target, {}, goal, params, reference)
        if direct then return direct end
    end
    if current then return current end
    local rescued = refreshRoute(camera, target, prior, params, reference, true)
    if rescued then return rescued end
    if surfaceCache and surfaceCache.target == target then
        local planes = surfaceCache.planes
        for _ = 1, math.min(CONFIG.FAST_PLANE_TESTS, #planes) do
            fastCursor = fastCursor % #planes + 1
            for i = 1, math.min(3, #goals) do
                local candidate = evaluateGoal(camera, target, { planes[fastCursor] },
                    goals[i], params, reference)
                if candidate then return candidate end
            end
        end
    end
    return nil
end

local function search(camera, target, token)
    if not weaponReady() then return nil end
    local root = rootOf(target)
    if not root then return nil end
    local params = makeParams(false)
    local goals = aimPoints(target)
    local best
    local previous = refreshRoute(camera, target, route, params, nativeDirection(camera), true)
    if previous then gradeRoute(camera, target, previous, params) end

    local function finish()
        if not weaponReady() or token ~= generation then return nil end
        -- Search results can age while the coroutine yields. Validate again now.
        local reference = nativeDirection(camera)
        local winner = refreshRoute(camera, target, best, params, reference, true)
        local retained = refreshRoute(camera, target, route, params, reference, true)
        if winner then gradeRoute(camera, target, winner, params) end
        if retained then gradeRoute(camera, target, retained, params) end
        if retained and (not winner or retained.score <= winner.score
            * (1 + CONFIG.PATH_HYSTERESIS) + 0.01) then return retained end
        return winner
    end

    local function tryGoal(sequence, goal)
        if not weaponReady() or token ~= generation then return nil end
        -- Resolve both positions now, rather than before a long search.
        local candidate = evaluateGoal(camera, target, sequence, goal, params, nativeDirection(camera))
        if candidate and (not best or candidate.score <= best.score) then
            gradeRoute(camera, target, candidate, params)
            if better(candidate, best) then
                best = candidate
                if not previous or candidate.score < previous.score
                    / (1 + CONFIG.PATH_HYSTERESIS) then route = candidate end
            end
        end
        return candidate
    end

    -- Check every body point for direct exposure first.
    for _, goal in ipairs(goals) do tryGoal({}, goal) end
    if best then return finish() end

    local planes = collectPlanes(camera.CFrame.Position, root.Position, makeParams(true), token)
    if not weaponReady() or token ~= generation then return nil end
    surfaceCache = { target = target, planes = planes }
    local began, lastYield = os.clock(), os.clock()
    local function alive()
        if not weaponReady() or token ~= generation or not rootOf(target) then return false end
        if os.clock() - lastYield > CONFIG.FRAME_SEARCH_BUDGET then
            task.wait()
            lastYield = os.clock()
        end
        return weaponReady() and token == generation
            and os.clock() - began < CONFIG.SEARCH_TIME_LIMIT
    end
    local function consider(sequence)
        for _, goal in ipairs(goals) do
            if not alive() then return false end
            local candidate = tryGoal(sequence, goal)
            -- A route that survives every perturbation already has a good body point.
            if candidate and candidate.robustness == 4 then break end
        end
        return true
    end

    -- Rotate coverage between searches instead of restarting the same prefix.
    -- Reserve most of the search window for two-bounce combinations.
    for _ = 1, #planes do
        singleCursor = singleCursor % #planes + 1
        if not consider({ planes[singleCursor] }) then return finish() end
        if os.clock() - began > CONFIG.SEARCH_TIME_LIMIT * 0.3 then break end
    end
    local pairsCount = #planes * (#planes - 1)
    for _ = 1, pairsCount do
        local index = pairCursor % pairsCount
        pairCursor = index + 1
        local i = math.floor(index / (#planes - 1)) + 1
        local j = index % (#planes - 1) + 1
        if j >= i then j = j + 1 end
        if not consider({ planes[i], planes[j] }) then return finish() end
        if best and best.robustness == 4 and os.clock() - began > 0.07 then break end
    end
    return finish()
end

local binding = "ReezaRicochetMouse_" .. player.UserId
local function setActivation(source, down)
    if stopped then return end
    if down then
        if not enabled or not windowFocused or UIS:GetFocusedTextBox() then return end
        activationInputs[source] = true
        if not weaponReady() then return end
        if not holding then
            holding = true
            local camera = workspace.CurrentCamera
            if camera then lockedTarget = chooseTarget(camera) end
        end
    else
        activationInputs[source] = nil
        if holding and next(activationInputs) == nil then reset() end
    end
end

local function pollSideButtons()
    if #rawReaders == 0 then return end
    -- Snapshot both states before changing activation to avoid a release/press gap.
    local first, second, valid = false, false, false
    local function normalize(value)
        if type(value) == "boolean" then return value end
        if value == 0 then return false end
        if value == 1 then return true end
        return nil
    end
    for _, reader in ipairs(rawReaders) do
        local ok, a, b = pcall(function()
            return reader.read(0x05), reader.read(0x06)
        end)
        if ok then
            a, b = normalize(a), normalize(b)
            if a ~= nil and b ~= nil then
                valid = true
                first, second = first or a, second or b
            end
        end
    end
    if not valid then
        if not rawKeyWarningShown then
            rawKeyWarningShown = true
            warn("Ricochet: raw readers rejected mouse VK codes or returned unsupported values; "
                .. "side buttons need a host-specific adapter. U remains available.")
        end
    end
    -- Record presses first so releasing another button does not reset an active hold.
    if first then setActivation("Side1", true) end
    if second then setActivation("Side2", true) end
    if not first then setActivation("Side1", false) end
    if not second then setActivation("Side2", false) end
end

local function stop()
    if stopped then return end
    stopped = true
    reset()
    RunService:UnbindFromRenderStep(binding)
    for _, connection in ipairs(connections) do connection:Disconnect() end
    for _, segment in ipairs(segments) do segment.a:Destroy(); segment.b:Destroy() end
    folder:Destroy()
end

connections[#connections + 1] = UIS.InputBegan:Connect(function(input, processed)
    if stopped then return end
    if input.KeyCode == Enum.KeyCode.F2 then stop(); return end
    if UIS:GetFocusedTextBox() then return end
    if input.KeyCode == Enum.KeyCode.F1 and not processed then
        enabled = not enabled
        reset()
        hide()
    elseif input.KeyCode == Enum.KeyCode.U and not processed and enabled then
        setActivation("U", true)
    end
end)
connections[#connections + 1] = UIS.InputEnded:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.U then setActivation("U", false) end
end)
connections[#connections + 1] = UIS.WindowFocusReleased:Connect(function()
    windowFocused = false
    reset()
end)
connections[#connections + 1] = UIS.WindowFocused:Connect(function()
    windowFocused = true
end)
connections[#connections + 1] = player.CharacterAdded:Connect(reset)
if script then connections[#connections + 1] = script.Destroying:Connect(stop) end

RunService:BindToRenderStep(binding, Enum.RenderPriority.Camera.Value + 1, function(dt)
    hide()
    if stopped or not enabled then return end
    local camera = workspace.CurrentCamera
    if not camera then return end
    if UIS:GetFocusedTextBox() then reset() end
    pollSideButtons()
    local equipped = equippedEnergyItem()
    if equipped ~= activeEnergyItem then
        activeEnergyItem = equipped
        clearAimState() -- Invalidate pending search work and retain held input states.
    end
    if not equipped then return end
    if not holding and next(activationInputs) ~= nil and windowFocused
        and not UIS:GetFocusedTextBox() then
        holding = true
    end
    if holding and lockedTarget and not eligible(lockedTarget) then
        generation, lockedTarget, route = generation + 1, nil, nil
        carry, nextSearch = Vector2.zero, 0
    end
    if holding and not lockedTarget then lockedTarget = chooseTarget(camera) end

    if holding and lockedTarget then
        route = fastAcquire(camera, lockedTarget)
        if route then
            lastGoodRoute, lastGoodTarget = route, lockedTarget
        else
            carry = Vector2.zero
            nextSearch = 0
        end
        if not searching and os.clock() >= nextSearch then
            searching = true
            local token, target = generation, lockedTarget
            -- Defer work until after this frame's mouse correction.
            task.defer(function()
                local ok, result = pcall(search, camera, target, token)
                if weaponReady() and token == generation then
                    if ok and result and (not route or (#route.sequence > 0
                        and result.score < route.score * 0.9)) then route = result end
                    nextSearch = os.clock() + (route and 0.3 or CONFIG.SEARCH_INTERVAL)
                    if not ok then warn("Ricochet search: " .. tostring(result)) end
                end
                searching = false
            end)
        end

        local root = rootOf(lockedTarget)
        if route and root then
            -- Recheck live geometry; only a real target intersection counts as a hit.
            local live = route -- fastAcquire already validated it in this frame.
            if live and live.hit then
                route = live
                local errorPixels = aimError(camera, live.direction)
                if errorPixels then
                    if errorPixels.Magnitude > CONFIG.DEADZONE_PIXELS then
                        local safeDt = math.clamp(dt, 0, 1 / 30)
                        local delta = errorPixels * (1 - math.exp(-CONFIG.SMOOTH_SPEED * safeDt))
                            * CONFIG.MOUSE_GAIN
                        local maximum = CONFIG.MAX_PIXELS_PER_SECOND * safeDt
                        if delta.Magnitude > maximum then delta = delta.Unit * maximum end
                        carry = carry + delta
                        local dx, dy = math.round(carry.X), math.round(carry.Y)
                        carry = carry - Vector2.new(dx, dy)
                        if (dx ~= 0 or dy ~= 0) and weaponReady() then
                            local ok, err = pcall(moveMouse, dx, dy)
                            if not ok then
                                warn("Ricochet mouse adapter failed: " .. tostring(err))
                                stop()
                                return
                            end
                        end
                    else carry = Vector2.zero end
                end
            else
                route, nextSearch, carry = nil, 0, Vector2.zero
            end
        else
            carry = Vector2.zero
        end
    end

    -- Preview the CURRENT mouse ray, not the route we have not yet reached.
    local root = holding and rootOf(lockedTarget)
    local shown = trace(camera.CFrame.Position, nativeDirection(camera),
        holding and lockedTarget or nil, root and root.Position or nil, makeParams(false))
    local color = shown.hit and Color3.fromRGB(100, 235, 165)
        or (holding and route and Color3.fromRGB(255, 190, 100)
        or Color3.fromRGB(102, 113, 255))
    for i = 1, math.min(3, #shown.points - 1) do
        local a, b = shown.points[i], shown.points[i + 1]
        local delta = b - a
        if delta.Magnitude > 0.01 then
            if i == 1 then a = a + delta.Unit * math.min(0.75, delta.Magnitude) end
            if (b - a).Magnitude > 0.01 then
                local segment = segments[i]
                segment.a.WorldPosition, segment.b.WorldPosition = a, b
                segment.beam.Color = ColorSequence.new(color)
                segment.beam.Enabled = true
            end
        end
    end
end)
