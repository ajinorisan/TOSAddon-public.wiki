雑に書いていく。基本的に自分用

データベース
https://gihyeonofsoul.com/

[[    レベル0の開きロングカッコ
]]    レベル0の閉じロングカッコ
[=[    レベル1の開きロングカッコ
]=]    レベル1の閉じロングカッコ
[===[ レベル3の開きロングカッコ
]===] レベル3の閉じロングカッコ

現在のフレームの幅が取れる。
ui.GetRatioWidth()

quickslot.RequestSave()--クイックスロットの現状を固定するコード。長年の悩みが消えた

keyboard.IsKeyDown("Z")--まじでとれる？

SendAddOnMsg

local pclist = session.GetLayerPCList();

iesidからobj取れるんか？
local itemobj = GetObjectByGuid(itemGUID);

function SET_MONB_ALWAYS_VISIBLE(handle, enable)
    session.ui.SetAlwaysVisible(handle, enable);
end

function GET_RADIOBTN_NUMBER(radioBtn)
	radioBtn = tolua.cast(radioBtn, "ui::CRadioButton");
	radioBtn = radioBtn:GetSelectedButton();
	return AtoI_N(radioBtn:GetName(), string.len(radioBtn:GetName()) - 1);
end

アイテムの名前取得色々
```
local item = session.GetInvItemByType(classid)
local obj = GetIES(use_item:GetObject())
dic.getTranslatedStr(obj.Name)--[イベント] チャレンジモード：[Lv.520] 分裂特異点入場券(1回)
obj.Name--@dicID_^*$ETC_20241111_076791$*^
obj.ClassName--ChallengeExpertModeCountUp_Ev_1
```

インベントリとかに持ってるアイテムのクラスIDとかを取得するコード。他にも色々取れるよ。
```
function runupdate()
 local frame = ui.GetFrame("inventory")
    frame:RunUpdateScript("get_id", 1);
end

function get_id(frame)

    if frame:IsVisible() == 1 then
        local icon = ui.GetLiftIcon()
        local info = icon:GetInfo()
        local type = info.type
        local iesid = info:GetIESID()
        local itemCls = GetClassByType("Item", type)
        local lifetime = GET_REMAIN_ITEM_LIFE_TIME(itemCls)
        CHAT_SYSTEM(tostring(itemCls.ClassID))
        return 1
    else
        return 0
    end
end
```

フレームの子要素を全て取得するコード。テーブルに入れてプリント
```
function child_name()
 local frame = ui.GetFrame("status")
    local statusGbox = GET_CHILD_RECURSIVELY(frame, "internalstatusBox")
    local childNames = {}
    local childCount = statusGbox:GetChildCount()
    for i = 0, childCount - 1 do
        local child = statusGbox:GetChildByIndex(i)
        table.insert(childNames, child:GetName())
    end

    for i, name in ipairs(childNames) do
        print(name)
    end
end
```

ヘアコスチュームのオプション名と数値が取れる
```
local liftIcon = ui.GetLiftIcon()
local iconInfo = liftIcon:GetInfo();
local guid = iconInfo:GetIESID();
local invItem = GET_ITEM_BY_GUID(guid);
local obj = GetIES(invItem:GetObject());
for i = 1, 3 do
    local propName = "HatPropName_" .. i;
    local propValue = "HatPropValue_" .. i;
    print(tostring(obj[propName]))
    print(tostring(obj[propValue]))
end
```

装備スロットのスロット名とインデックスが取れる
```
function child_name()
    local equipItemList = session.GetEquipItemList();
    local cnt = equipItemList:Count();
    local count = 0

    for i = 0, cnt - 1 do
        local equipItem = equipItemList:GetEquipItemByIndex(i);
        local spotName = item.GetEquipSpotName(equipItem.equipSpot);
        local iesid = tostring(equipItem:GetIESID())
        local itemtype = equipItem.type;
        local iteminfo = session.GetEquipItemByType(itemtype);
        print(tostring(spotName) .. ":" .. i)
    end
end
```

IESIDからIESを取得してClassIDとかClassNameとか取得
```
 local summonedPet = GET_SUMMONED_PET();--IESIDを取得
    local obj = summonedPet:GetObject();
    obj = GetIES(obj);--IESIDからIESを取得
    print(tostring(obj.ClassID))--ClassIDを取得

--こっちの方が汎用性高そう
local item = session.GetInvItemByGuid(iesid);
        local itemobj = GetIES(item:GetObject());
        local classid = itemobj.ClassID
        local classname = itemobj.ClassName

--これが一番簡単やった。でも結局ログインキャラが持ってないとnilになる。
local itemObj = GetObjectByGuid(g.settings[character.name].SHIRT.iesid)
```
OBJからIMAGEを取得してボタンにしちゃうコード
```
 local btn = frame:CreateOrGetControl("button", "pet_btn", 0, 0, 30, 25)
        AUTO_CAST(btn)
        btn:SetSkinName("None")
 local summonedPet = session.pet.GetSummonedPet();
 local obj = summonedPet:GetObject();
        local classid = GetIES(obj);
        local imageName = GET_ITEM_ICON_IMAGE(classid);
        btn:SetText("{img " .. imageName .. " 25 25}")
```

Image取得第2
```
 local equipItemList = session.GetEquipItemList();
    local cnt = equipItemList:Count();
    local count = 0

    for i = 0, cnt - 1 do
        local equipItem = equipItemList:GetEquipItemByIndex(i);
        local spotName = item.GetEquipSpotName(equipItem.equipSpot);
        local iesid = tostring(equipItem:GetIESID())
        local itemtype = equipItem.type;--=ClassID
        local iteminfo = session.GetEquipItemByType(itemtype);
        local itemCls = GetClassByType('Item', itemtype)
        print(tostring(itemCls))
        local iconImg = GET_ITEM_ICON_IMAGE(itemCls, 'Icon')
        print(tostring(iconImg))
end
```

addonsにフォルダーがあるか無いか監視してなければ作成。アドオン導入時の1回だけ動く
```
function g.mkdir_new_folder()
    local folder_path = string.format("../addons/%s", addonNameLower)
    local file_path = string.format("../addons/%s/mkdir.txt", addonNameLower)
    local file = io.open(file_path, "r")
    if not file then
        os.execute('mkdir "' .. folder_path .. '"')
        file = io.open(file_path, "w")
        if file then
            file:write("A new file has been created")
            file:close()
        end
    else
        file:close()
    end
end
g.mkdir_new_folder()
```

アドオンタイマー
```
 local timer = frame:CreateOrGetControl("timer", "addontimer", 0, 0);
        AUTO_CAST(timer)
        timer:SetUpdateScript("NOCHECK_MONITOR_MONB");
        timer:Start(0.1);

  timer:Stop();
```

sessionの中身
```
1階層: GetDBSysTime, Type: function
1階層: GetSessionObjectByName, Type: function
1階層: IsWarpDisabledRaidMap, Type: function
1階層: GetGuildInfo, Type: function
1階層: GetMyPageOwnerHandle, Type: function
1階層: RaidResurrectDialog, Type: function
1階層: GetHelpReadByIndex, Type: function
1階層: SetVirtualSkillMap, Type: function
1階層: SetMyPageOwnerHandle, Type: function
1階層: GetTempItemIDList, Type: function
1階層: GetAchieveList, Type: function
1階層: GetSocialSellModeItemList, Type: function
1階層: ResetVirtualSkillMap, Type: function
1階層: GetEquipItemBySpot, Type: function
1階層: IsEquipWeaponAbil, Type: function
1階層: ReqAchieveLevelReward, Type: function
1階層: GetLoginTime, Type: function
1階層: GetSkillPoint, Type: function
1階層: GetPcTotalJobGrade, Type: function
1階層: AddGuestBookComment, Type: function
1階層: GetGuestPageCount, Type: function
1階層: GetRecipeList, Type: function
1階層: IsSoloChallengeMap, Type: function
1階層: GetMapFogSearchRate, Type: function
1階層: job, Type: table, contains:
  ->2階層: ReqUnEquipItemAll, Type: function
  ->2階層: ReqRemoveClassSnapshot, Type: function
  ->2階層: GetClassResetPointGainExp, Type: function
  ->2階層: ReqRankReset, Type: function
  ->2階層: ReqClassResetPoint, Type: function
  ->2階層: GetClassResetPointExp, Type: function
  ->2階層: SetClassResetPointInfo, Type: function
  ->2階層: ReqMultipleClassExchange, Type: function
  ->2階層: ReqCtrlTypeReset, Type: function
  ->2階層: ReqRenameClassSnapshot, Type: function
  ->2階層: ReqApplyClassSnapshot, Type: function
  ->2階層: ReqClassExchange, Type: function
  ->2階層: ReqSaveClassSnapshot, Type: function
1階層: MyPageModeOn, Type: function
1階層: IsGameStarted, Type: function
1階層: loginInfo, Type: table, contains:
  ->2階層: GetPremiumStateArg, Type: function
  ->2階層: GetUserID, Type: function
  ->2階層: IsPremiumState, Type: function
  ->2階層: GetBuySlotCount, Type: function
  ->2階層: GetUserBalance, Type: function
  ->2階層: GetTokenTime, Type: function
  ->2階層: GetChannel, Type: function
  ->2階層: GetPremiumState, Type: function
  ->2階層: GetAID, Type: function
  ->2階層: GetSquireMapID, Type: function
1階層: GetModeType, Type: function
1階層: AddItemIDWithAmount, Type: function
1階層: GetForgeryNeckItem, Type: function
1階層: DontUseMinimap, Type: function
1階層: IsMissionMap, Type: function
1階層: GetMapFogRevealRate, Type: function
1階層: UpdateMaxStamina, Type: function
1階層: IsVisibleNPC, Type: function
1階層: ResetRecipeList, Type: function
1階層: beautyshop, Type: table, contains:
  ->2階層: RequestStampInfo, Type: function
  ->2階層: SendCancelTryItOn, Type: function
  ->2階層: GetPurchasedHair, Type: function
  ->2階層: ResetPurchaseItemList, Type: function
  ->2階層: SendTryItOnItemList, Type: function
  ->2階層: AddTryItOnItem, Type: function
  ->2階層: ResetTryItOnItemList, Type: function
  ->2階層: AddPurchaseItem, Type: function
  ->2階層: GetPurchasedHairCount, Type: function
  ->2階層: SendPurchaseItemList, Type: function
  ->2階層: RequestPurchasedHairList, Type: function
1階層: HaveAchieve, Type: function
1階層: GetSkillList, Type: function
1階層: GetItemIDList, Type: function
1階層: GetMaxEXP, Type: function
1階層: SetWarehouseItemIndex, Type: function
1階層: RemoveVirtualSkillMap, Type: function
1階層: dummyPC, Type: table, contains:
  ->2階層: DUMMY_PC, Type: table, contains:
    -->3階層: GetObject, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetHandle, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: GetStrCID, Type: function
    -->3階層: GetIconInfo, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetHP, Type: function
    -->3階層: IsEnableSession, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: GetHiredTime, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetMHP, Type: function
    -->3階層: GetAiType, Type: function
    -->3階層: __le, Type: function
    -->3階層: GetSession, Type: function
1階層: bindFunc, Type: table, contains:
  ->2階層: PUSH_MSG_INFO, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: GetCallBack, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetMsg, Type: function
    -->3階層: GetKey, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: __call, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
  ->2階層: GetMakingPuzzle, Type: function
  ->2階層: GetPadCaptureStackCount, Type: function
  ->2階層: RemovePushMsg, Type: function
  ->2階層: PushItemMsgQueue, Type: function
  ->2階層: GetPushMsgByKey, Type: function
  ->2階層: ClearItemMsgQueue, Type: function
  ->2階層: PopItemMsgQueue, Type: function
  ->2階層: GetPushMsgByIndex, Type: function
  ->2階層: GetItemMsgQueueSize, Type: function
  ->2階層: GetPushMsgCount, Type: function
  ->2階層: AddPushMsg, Type: function
  ->2階層: GetMakingPuzzleCount, Type: function
1階層: GetEquipItemByGuid, Type: function
1階層: GetForgeryRing2Item, Type: function
1階層: GetMyHandle, Type: function
1階層: SetForgeryNeckItemGuid, Type: function
1階層: link, Type: table, contains:
  ->2階層: CreateOrGetGCLinkObject, Type: function
  ->2階層: GC_OBJECT_WRAPPER, Type: table, contains:
    -->3階層: GetObject, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: ApplySocketOption, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetEquipGemRoastingLv, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: IsAvailableSocket, Type: function
    -->3階層: GetEquipGemExp, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetEquipGemID, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetAdditionalModifiedString, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __le, Type: function
    -->3階層: GetEquipGemLv, Type: function
  ->2階層: GetGCLinkObject, Type: function
1階層: SetForgeryRing2ItemGuid, Type: function
1階層: mission, Type: table, contains:
  ->2階層: GetMGameInfo, Type: function
  ->2階層: SetAdvBoxInfo, Type: function
  ->2階層: ADVBOX_UI_INFO_LIST, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: size, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: at, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
  ->2階層: ClearUIInfo, Type: function
  ->2階層: LAYER_PC_INFO_LIST_C, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: size, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: at, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
  ->2階層: GetTeam, Type: function
  ->2階層: MGAME_INFO, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetTeamCount, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetUserValue, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetPCByHandle, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetRewardByCID, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: needWinCnt, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetTeamByNumber, Type: function
    -->3階層: GetTeam, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: needWinCnt, Type: function
  ->2階層: ADVBOX_UI_INFO, Type: table, contains:
    -->3階層: GetItemCount, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetFrameName, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: GetItem, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetBoxName, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: teamID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: teamID, Type: function
  ->2階層: ADVBOX_ITEM_INFO, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: index, Type: function
      ---->4階層: colWidth, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetTitleName, Type: function
    -->3階層: GetPropName, Type: function
    -->3階層: GetFormat, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: index, Type: function
      ---->4階層: colWidth, Type: function
  ->2階層: TOURNAMENT_TEAM, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetPCByHandle, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetPC, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: teamNumber, Type: function
      ---->4階層: gaming, Type: function
      ---->4階層: lose, Type: function
      ---->4階層: step, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetPCCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: teamNumber, Type: function
      ---->4階層: gaming, Type: function
      ---->4階層: lose, Type: function
      ---->4階層: step, Type: function
  ->2階層: LAYER_PC_INFO_C, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetIESObject, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: __call, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
  ->2階層: GetAdvBoxList, Type: function
  ->2階層: C_LAYER_TEAM, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetPCList, Type: function
    -->3階層: GetByCID, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: __call, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
1階層: ability, Type: table, contains:
  ->2階層: GetAbilityPoint, Type: function
1階層: guildcooldown, Type: table, contains:
  ->2階層: GetRemainSec, Type: function
  ->2階層: Validate, Type: function
1階層: SetVirtualSkill, Type: function
1階層: GetAbilityByName, Type: function
1階層: IsShowSelDlgMsgBox, Type: function
1階層: chatballoonskin, Type: table, contains:
  ->2階層: GetChatBalloonSkinDataByClassID, Type: function
  ->2階層: GetChatBalloonSkin, Type: function
  ->2階層: GetChatBalloonSkinDataByClassName, Type: function
1階層: GodProtection, Type: table, contains:
  ->2階層: GetRemoveItemIDbyIndex, Type: function
  ->2階層: GetLegendItemListCount, Type: function
  ->2階層: GetItemIDbyIndex, Type: function
  ->2階層: GetEndTime, Type: function
  ->2階層: GetRemoveItemListCount, Type: function
  ->2階層: GetIsLegendItembyIndex, Type: function
  ->2階層: GetTotalItemCount, Type: function
  ->2階層: GetSilverCost, Type: function
  ->2階層: GetLegendItemIdbyIndex, Type: function
  ->2階層: GetItemListCount, Type: function
1階層: GetHelpTypeByIndex, Type: function
1階層: GetInvItemByName, Type: function
1階層: AddBuyMode, Type: function
1階層: SellModeOn, Type: function
1階層: DeleteSellMode, Type: function
1階層: BuildInvItemSortedList, Type: function
1階層: AddItemID, Type: function
1階層: IsMultipleSelect, Type: function
1階層: GetMapName, Type: function
1階層: GetMyPageCount, Type: function
1階層: GetTargetGuestBook, Type: function
1階層: GetSkillByName, Type: function
1階層: GetTargetMyPage, Type: function
1階層: minimap, Type: table, contains:
  ->2階層: UpdateChallengeModePortalMark, Type: function
  ->2階層: MINIMAP_ICON_INFO, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetName, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: IsBlink, Type: function
    -->3階層: GetKey, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: scale, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetImage, Type: function
    -->3階層: GetCBFunc, Type: function
    -->3階層: GetPos, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: scale, Type: function
  ->2階層: AddIconInfo, Type: function
  ->2階層: RemoveIconInfo, Type: function
1階層: SetForgeryRing1ItemGuid, Type: function
1階層: GetCurrentShopName, Type: function
1階層: GetSoldItemList, Type: function
1階層: DeleteMyPageComment, Type: function
1階層: ResetItemList, Type: function
1階層: GetBTreeInfo, Type: function
1階層: GetEquipSpotByGUID, Type: function
1階層: AddMyPageComment, Type: function
1階層: tooltip, Type: table, contains:
  ->2階層: GetTooltipObject, Type: function
1階層: GetInvItemCountByType, Type: function
1階層: GetMultipleCountMax, Type: function
1階層: weeklyboss, Type: table, contains:
  ->2階層: GetWeeklyBossStartTime, Type: function
  ->2階層: CanAcceptRankingReward, Type: function
  ->2階層: GetClassRankingRewardSize, Type: function
  ->2階層: IsEnableClassRankingSeason, Type: function
  ->2階層: GetWeeklyBossAccumulatedDamage, Type: function
  ->2階層: GetRankInfoGuildID, Type: function
  ->2階層: GetTotalRankCount, Type: function
  ->2階層: GetRankInfoTeamName, Type: function
  ->2階層: GetMyBaseJobRankInfo, Type: function
  ->2階層: GetRankingRewardToString, Type: function
  ->2階層: GetClassRankingRewardToString, Type: function
  ->2階層: GetWeeklyBossEndTime, Type: function
  ->2階層: GetPatternInfo, Type: function
  ->2階層: GetNowWeekNum, Type: function
  ->2階層: GetRankInfoListSize, Type: function
  ->2階層: GetMyDamageInfoToString, Type: function
  ->2階層: GetMyRankInfo, Type: function
  ->2階層: CanAcceptClassRankingReward, Type: function
  ->2階層: GetAbsolutedRewardToString, Type: function
  ->2階層: GetAbsolutedSectionToString, Type: function
  ->2階層: CanAcceptAbsoluteReward, Type: function
  ->2階層: GetRankInfoDamage, Type: function
  ->2階層: GetRankingRewardSize, Type: function
  ->2階層: WEEKLY_BOSS_PATTERN_INFO, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: .collector, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetMapPatternIDByIndex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: RaceType, Type: function
      ---->4階層: MonsterClassName, Type: function
      ---->4階層: ArmorMaterial, Type: function
      ---->4階層: mapClassID, Type: function
      ---->4階層: Attribute, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetMapPatternCount, Type: function
    -->3階層: GetPatternIDByIndex, Type: function
    -->3階層: GetPatternCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: RaceType, Type: function
      ---->4階層: MonsterClassName, Type: function
      ---->4階層: ArmorMaterial, Type: function
      ---->4階層: mapClassID, Type: function
      ---->4階層: Attribute, Type: function
1階層: GetAbilityByIndex, Type: function
1階層: social, Type: table, contains:
  ->2階層: GetSocialInfo, Type: function
  ->2階層: GetMySocialInfo, Type: function
  ->2階層: PC_SOCIAL_INFO, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetPCComment, Type: function
    -->3階層: GetTeamComment, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: __call, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: __eq, Type: function
1階層: GetGuildMemberList, Type: function
1階層: GetEXP, Type: function
1階層: GetInvItem, Type: function
1階層: TribulationSystem, Type: table, contains:
  ->2階層: GetIndunInfoTribulationPatternDescByIndex, Type: function
  ->2階層: GetTribulationClassNameByIndex, Type: function
  ->2階層: GetTribulationPatternClassNameByIndex, Type: function
  ->2階層: GetTribulationIconByIndex, Type: function
  ->2階層: GetIndunInfoTribulationPatternIconByIndex, Type: function
  ->2階層: GetTribulationPatternDescByIndex, Type: function
  ->2階層: IsTribulationStoneUnderCount, Type: function
  ->2階層: GetSelectedTribulationCount, Type: function
  ->2階層: GetSelectedTribulationDesc, Type: function
  ->2階層: GetTribulationRankByIndex, Type: function
  ->2階層: GetIndunInfoTribulationPatternTitleByIndex, Type: function
  ->2階層: GetIndunInfoTribulationDescByIndex, Type: function
  ->2階層: GetIndunInfoTribulationPatternRankByIndex, Type: function
  ->2階層: GetTribulationPatternCostByIndex, Type: function
  ->2階層: GetInvCountTribulationStone, Type: function
  ->2階層: GetTribulationDescByIndex, Type: function
  ->2階層: GetTribulationPatternIconByIndex, Type: function
  ->2階層: GetTribulationPatternTitleByIndex, Type: function
  ->2階層: GetIndunInfoTribulationPatternCount, Type: function
  ->2階層: GetSelectedTribulationToolTip, Type: function
  ->2階層: StartPilgrimTrials, Type: function
  ->2階層: GetIndunInfoTribulationIconByIndex, Type: function
  ->2階層: GetSelectedTribulationIcon, Type: function
  ->2階層: GetTribulationCount, Type: function
  ->2階層: GetTribulationPatternCount, Type: function
  ->2階層: GetTribulationCostByIndex, Type: function
  ->2階層: ReadyPilgrimTrials, Type: function
  ->2階層: GetIndunInfoTribulationCount, Type: function
  ->2階層: GetTribulationPatternRankByIndex, Type: function
  ->2階層: SendRequestTribulationInfoByIndunInfo, Type: function
  ->2階層: GetIndunInfoTribulationRankByIndex, Type: function
  ->2階層: DeSelectTribulation, Type: function
  ->2階層: SelectTribulation, Type: function
  ->2階層: GetTribulationTitleByIndex, Type: function
  ->2階層: GetIndunInfoTribulationTitleByIndex, Type: function
1階層: GetSklOverHeat, Type: function
1階層: ui, Type: table, contains:
  ->2階層: NXASalesItem, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: desc, Type: function
      ---->4階層: prepaidOnly, Type: function
      ---->4階層: price, Type: function
      ---->4階層: itemID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: desc, Type: function
      ---->4階層: prepaidOnly, Type: function
      ---->4階層: price, Type: function
      ---->4階層: itemID, Type: function
  ->2階層: GetChatMsg, Type: function
  ->2階層: GetChatMsgInfo, Type: function
  ->2階層: Getlistitem_TPITEM_ADDITIONAL_INFO_Map_byID, Type: function
  ->2階層: INGAMESHOP_ITEM_LIST, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetName, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetImgName, Type: function
    -->3階層: GetItemGuid, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: GetProductName, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: addtp, Type: function
      ---->4階層: price, Type: function
      ---->4階層: itemid, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetPriceUnit, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: addtp, Type: function
      ---->4階層: price, Type: function
      ---->4階層: itemid, Type: function
  ->2階層: Clear_NISMS_ItemList, Type: function
  ->2階層: GetMic, Type: function
  ->2階層: IsAlwaysVisible, Type: function
  ->2階層: GetNXASalesItemCount, Type: function
  ->2階層: Get_NISMS_ItemInfo, Type: function
  ->2階層: TPITEM_Banner_INFO, Type: table, contains:
    -->3階層: GetimagePath, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetclickUrl, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: clickUrl, Type: function
      ---->4階層: category, Type: function
      ---->4階層: imagePath, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetCategory, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: clickUrl, Type: function
      ---->4階層: category, Type: function
      ---->4階層: imagePath, Type: function
  ->2階層: Pop_GreaterHot_Queue, Type: function
  ->2階層: GetSizeTPItemBannerCategory, Type: function
  ->2階層: Push_GreaterHot_Queue, Type: function
  ->2階層: GetTPItemBannerCategoryByIndex, Type: function
  ->2階層: SetAlwaysVisible, Type: function
  ->2階層: GetIngameShopItemListSize, Type: function
  ->2階層: ReTry_InsertQueue_byMap, Type: function
  ->2階層: Get_NISMS_ItemList, Type: function
  ->2階層: GetTotalBalance, Type: function
  ->2階層: Clear_GreaterHot_Queue, Type: function
  ->2階層: Getlistitem_TPITEM_ADDITIONAL_INFO_Map_byIndex, Type: function
  ->2階層: GetNXASalesItemByIndex, Type: function
  ->2階層: Clear_TPITEM_ADDITIONAL_INFO_Map, Type: function
  ->2階層: InsertTPItemBannerListCategory, Type: function
  ->2階層: Get_NISMS_CashInven_ItemInfo, Type: function
  ->2階層: NISMS_ITEM_LIST, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetTpItemClsID, Type: function
    -->3階層: GetName, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetLimitOnce, Type: function
    -->3階層: GetImgAddress, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: limitOnce, Type: function
      ---->4階層: imgAddress, Type: function
      ---->4階層: itemid, Type: function
      ---->4階層: categoryNo, Type: function
      ---->4階層: tpItemClsId, Type: function
      ---->4階層: price, Type: function
      ---->4階層: name, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetCategoryNo, Type: function
    -->3階層: GetTpItemPrice, Type: function
    -->3階層: GetItemID, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: limitOnce, Type: function
      ---->4階層: imgAddress, Type: function
      ---->4階層: itemid, Type: function
      ---->4階層: categoryNo, Type: function
      ---->4階層: tpItemClsId, Type: function
      ---->4階層: price, Type: function
      ---->4階層: name, Type: function
  ->2階層: TPITEM_ADDITIONAL_INFO, Type: table, contains:
    -->3階層: GetRecommandNO, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: bRecommandNO, Type: function
      ---->4階層: nIsHot, Type: function
      ---->4階層: nclsID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetIsHot, Type: function
    -->3階層: GetItemID, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: bRecommandNO, Type: function
      ---->4階層: nIsHot, Type: function
      ---->4階層: nclsID, Type: function
  ->2階層: GetPrepaidBalance, Type: function
  ->2階層: Get_NISMS_CashInven_ItemListSize, Type: function
  ->2階層: Clear_NISMS_CashInven_ItemList, Type: function
  ->2階層: GetSize_TPITEM_ADDITIONAL_INFO_Map, Type: function
  ->2階層: GetRemainCash, Type: function
  ->2階層: GetMsgInfoSize, Type: function
  ->2階層: NISMS_CASHINVEN_ITEM_LIST, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: GetProductName, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetItemClsId, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetOrderNo, Type: function
    -->3階層: GetItemClsID, Type: function
    -->3階層: GetOrderQuantity, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: ItemClsId, Type: function
      ---->4階層: UnitPrice, Type: function
      ---->4階層: OrderNo, Type: function
      ---->4階層: OrderDate, Type: function
      ---->4階層: OrderQuantity, Type: function
      ---->4階層: OrderPrice, Type: function
      ---->4階層: ProductNo, Type: function
      ---->4階層: ProductName, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetOrderDate, Type: function
    -->3階層: GetOrderPrice, Type: function
    -->3階層: GetUnitPrice, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: ItemClsId, Type: function
      ---->4階層: UnitPrice, Type: function
      ---->4階層: OrderNo, Type: function
      ---->4階層: OrderDate, Type: function
      ---->4階層: OrderQuantity, Type: function
      ---->4階層: OrderPrice, Type: function
      ---->4階層: ProductNo, Type: function
      ---->4階層: ProductName, Type: function
  ->2階層: SetRemainCash, Type: function
  ->2階層: Get_NISMS_CashInven_ItemList, Type: function
  ->2階層: GetCreditBalance, Type: function
  ->2階層: GetIngameShopItemInfo, Type: function
  ->2階層: Get_NISMS_ItemListSize, Type: function
  ->2階層: RemoveMicHead, Type: function
  ->2階層: GetNXASalesItemList, Type: function
1階層: GetSklCoolDown, Type: function
1階層: BuyModeOn, Type: function
1階層: GetWasBarrack, Type: function
1階層: SetSelectDlgList, Type: function
1階層: SetNumberRangeInit, Type: function
1階層: GetEquipItemByName, Type: function
1階層: GetMyPageCommentTime, Type: function
1階層: IsAutoChallengeMap, Type: function
1階層: GetSkillByGuid, Type: function
1階層: HaveSkillInVirtual, Type: function
1階層: GetRulletList, Type: function
1階層: GetChatMacroList, Type: function
1階層: ReqAchieveExchangeEventReward, Type: function
1階層: GetAbilityList, Type: function
1階層: GetModeTime, Type: function
1階層: CanChangeJob, Type: function
1階層: GetMCCSkill, Type: function
1階層: worldPVP, Type: table, contains:
  ->2階層: GetGuildPVPStartDay, Type: function
  ->2階層: GetReadyCount, Type: function
  ->2階層: GetPVPTableCount, Type: function
  ->2階層: GetPrevRankInfoCount, Type: function
  ->2階層: GetPrevSeasonMyGuildRank, Type: function
  ->2階層: GetTeamBattlePrevRankInfoCount, Type: function
  ->2階層: GetPVPTableByIndex, Type: function
  ->2階層: GetRankInfoByIndex, Type: function
  ->2階層: GetTeamBattleRankInfoCount, Type: function
  ->2階層: GetCurrentWorldPVPSeason, Type: function
  ->2階層: GetPrevRankInfoByIndex, Type: function
  ->2階層: IsPlayingType, Type: function
  ->2階層: PUBLIC_GAME_INFO, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: CreateTeamInfo, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: gameMMR, Type: function
      ---->4階層: guid, Type: function
      ---->4階層: gameType, Type: function
      ---->4階層: playTime, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: gameMMR, Type: function
      ---->4階層: guid, Type: function
      ---->4階層: gameType, Type: function
      ---->4階層: playTime, Type: function
  ->2階層: GetPublicGameCount, Type: function
  ->2階層: GetRankProp, Type: function
  ->2階層: GetAllSeasonTopRankInfoCount, Type: function
  ->2階層: GetRankInfoCount, Type: function
  ->2階層: GetPlayTypeCount, Type: function
  ->2階層: GetState, Type: function
  ->2階層: GetTeamBattlePrevRankInfoByIndex, Type: function
  ->2階層: GetPublicGameByIndex, Type: function
  ->2階層: GetTeamBattlePrevRankInfoByAID, Type: function
  ->2階層: GetTeamBattlePVPObject, Type: function
  ->2階層: GetTeamBattleRankInfoByIndex, Type: function
  ->2階層: GetNotReadyCount, Type: function
  ->2階層: GetRemainSecondToNextSeason, Type: function
  ->2階層: GetTeamBattleRankInfoByAID, Type: function
  ->2階層: GetGuildPVPEndDay, Type: function
  ->2階層: GetCurrentGuildPVPSeason, Type: function
  ->2階層: DAY_INFO, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __call, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: .collector, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: year, Type: function
      ---->4階層: day, Type: function
      ---->4階層: month, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: year, Type: function
      ---->4階層: day, Type: function
      ---->4階層: month, Type: function
  ->2階層: GetPVPObject, Type: function
  ->2階層: CreateDayOfWeekVec, Type: function
  ->2階層: GetRankInfoByCID, Type: function
  ->2階層: GetTodayTime, Type: function
  ->2階層: GetAllSeasonTopRankInfoByIndex, Type: function
  ->2階層: GetPrevRankInfoByCID, Type: function
  ->2階層: GetPlayTypeByIndex, Type: function
1階層: GetGuestPageCommentTime, Type: function
1階層: GetSelectItemList, Type: function
1階層: SquadSystem, Type: table, contains:
  ->2階層: GetSquadMemberList, Type: function
  ->2階層: GetSquadMaxCount, Type: function
  ->2階層: IsMySquad, Type: function
  ->2階層: GetSquadName, Type: function
1階層: GetChangeJobHotRank, Type: function
1階層: IsFurniture, Type: function
1階層: mapUI, Type: table, contains:
  ->2階層: AddNPCInfo, Type: function
  ->2階層: MAPUI_NPC_INFO, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: state, Type: function
      ---->4階層: npcName, Type: function
      ---->4階層: questProp, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: state, Type: function
      ---->4階層: npcName, Type: function
      ---->4階層: questProp, Type: function
  ->2階層: ClearNPCInfo, Type: function
1階層: IsBoss, Type: function
1階層: EquipAchieve, Type: function
1階層: IsGM, Type: function
1階層: GetSelectItemByIndex, Type: function
1階層: autoSeller, Type: table, contains:
  ->2階層: BuyWithMaterialItem, Type: function
  ->2階層: CreateToGroup, Type: function
  ->2階層: ClearGroup, Type: function
  ->2階層: SetTitle, Type: function
  ->2階層: GetMyAutoSellerShopState, Type: function
  ->2階層: RemoveByType, Type: function
  ->2階層: RemoveByIndex, Type: function
  ->2階層: BuyerClose, Type: function
  ->2階層: BuyEnchantBuff, Type: function
  ->2階層: GetHistoryCount, Type: function
  ->2階層: SellMyShopItem, Type: function
  ->2階層: BuyItems, Type: function
  ->2階層: GetCount, Type: function
  ->2階層: GetByIndex, Type: function
  ->2階層: GetHistoryByIndex, Type: function
  ->2階層: BuyWithPluralMaterialItem, Type: function
  ->2階層: RequestRegister, Type: function
  ->2階層: Buy, Type: function
  ->2階層: BuySquireBuff, Type: function
  ->2階層: Close, Type: function
  ->2階層: GetByType, Type: function
  ->2階層: GetShopBaseInfo, Type: function
  ->2階層: RequestOpenShop, Type: function
  ->2階層: GetTitle, Type: function
1階層: GetTargetBossHandle, Type: function
1階層: boruta_ranking, Type: table, contains:
  ->2階層: GetNowWeekNum, Type: function
  ->2階層: GetRankInfoClearTime, Type: function
  ->2階層: GetGuildRank, Type: function
  ->2階層: GetRankInfoListSize, Type: function
  ->2階層: GetRankInfoGuildName, Type: function
  ->2階層: GetRankInfoGuildID, Type: function
  ->2階層: GetBorutaEndTime, Type: function
  ->2階層: RewardAccepted, Type: function
  ->2階層: GetBorutaStartTime, Type: function
1階層: rank, Type: table, contains:
  ->2階層: GetDamage, Type: function
  ->2階層: GetGuildName, Type: function
  ->2階層: GetTeamName, Type: function
  ->2階層: GetRecentSeason, Type: function
  ->2階層: GetSeasonNum, Type: function
  ->2階層: GetMyDamage, Type: function
  ->2階層: GetMyTier, Type: function
  ->2階層: GetGuildID, Type: function
  ->2階層: GetAID, Type: function
  ->2階層: GetPrevSeason, Type: function
  ->2階層: GetTime, Type: function
  ->2階層: IsReceivedReward, Type: function
  ->2階層: GetTier, Type: function
  ->2階層: GetMyGuildName, Type: function
  ->2階層: GetMyGuildID, Type: function
  ->2階層: GetMyTeamName, Type: function
  ->2階層: GetMyTime, Type: function
  ->2階層: GetMyAID, Type: function
  ->2階層: GetRewardByString, Type: function
  ->2階層: GetRank, Type: function
  ->2階層: GetMyRank, Type: function
  ->2階層: GetCurrentDungeon, Type: function
1階層: fieldboss, Type: table, contains:
  ->2階層: GetMyRank, Type: function
  ->2階層: GetRankInfoScore, Type: function
  ->2階層: GetPatternInfo, Type: function
  ->2階層: GetMyScore, Type: function
  ->2階層: GetTotalRankCount, Type: function
  ->2階層: FIELD_BOSS_PATTERN_INFO, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: .collector, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetMapPatternIDByIndex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: .set, Type: table, contains:
      ---->4階層: RaceType, Type: function
      ---->4階層: MonsterClassName, Type: function
      ---->4階層: ArmorMaterial, Type: function
      ---->4階層: mapClassID, Type: function
      ---->4階層: Attribute, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetMapPatternCount, Type: function
    -->3階層: GetPatternIDByIndex, Type: function
    -->3階層: GetPatternCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: RaceType, Type: function
      ---->4階層: MonsterClassName, Type: function
      ---->4階層: ArmorMaterial, Type: function
      ---->4階層: mapClassID, Type: function
      ---->4階層: Attribute, Type: function
1階層: GetAchievePoint, Type: function
1階層: barrack, Type: table, contains:
  ->2階層: BARRACK_PC, Type: table, contains:
    -->3階層: GetEquipObj, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetRepID, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: GetCID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetDummyPCZoneID, Type: function
    -->3階層: GetSilver, Type: function
    -->3階層: __le, Type: function
    -->3階層: GetApc, Type: function
  ->2階層: SetSelectSlot, Type: function
  ->2階層: ACCOUNT, Type: table, contains:
    -->3階層: GetTeamLevelCurExp, Type: function
    -->3階層: __mul, Type: function
    -->3階層: GetBySlot, Type: function
    -->3階層: __eq, Type: function
    -->3階層: GetFamilyName, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: GetMaxFishingItemBagSlotCount, Type: function
    -->3階層: GetThemaName, Type: function
    -->3階層: GetPCCountForAllLayer, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetTeamLevelMaxExp, Type: function
    -->3階層: IsTutorialCleared, Type: function
    -->3階層: GetBarrackPCCount, Type: function
    -->3階層: GetPetVec, Type: function
    -->3階層: GetTotalPetCount, Type: function
    -->3階層: GetPCCount, Type: function
    -->3階層: GetBarrackCharEtcProp, Type: function
    -->3階層: GetPCByIndexForAllLayer, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetBuySlotCount, Type: function
    -->3階層: GetTotalSlotCount, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetBarrackPCByIndex, Type: function
    -->3階層: GetByStrCID, Type: function
    -->3階層: GetPCByIndex, Type: function
    -->3階層: GetTeamLevel, Type: function
    -->3階層: GetAccountWarehouseSlotCount, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: GetPetCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: GetByPCName, Type: function
  ->2階層: GetEquipItemByGuid, Type: function
  ->2階層: GetCurrentAccount, Type: function
  ->2階層: GetMyAccount, Type: function
1階層: GetSessionObject, Type: function
1階層: guildbuilding, Type: table, contains:
  ->2階層: GetByHandle, Type: function
  ->2階層: GetHandleCountByGroup, Type: function
  ->2階層: GetHandleByGroup, Type: function
1階層: soloDungeon, Type: table, contains:
  ->2階層: StageScore, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: highClearTime, Type: function
      ---->4階層: curStage, Type: function
      ---->4階層: highStage, Type: function
      ---->4階層: highRanking, Type: function
      ---->4階層: curRanking, Type: function
      ---->4階層: curClearTime, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: highClearTime, Type: function
      ---->4階層: curStage, Type: function
      ---->4階層: highStage, Type: function
      ---->4階層: highRanking, Type: function
      ---->4階層: curRanking, Type: function
      ---->4階層: curClearTime, Type: function
  ->2階層: ClearRanking, Type: function
  ->2階層: GetMyRank, Type: function
  ->2階層: GetStageScore, Type: function
  ->2階層: GetRankingByIndex, Type: function
  ->2階層: SetMyRankingByControlType, Type: function
  ->2階層: GetMyScore, Type: function
  ->2階層: GetRankingCount, Type: function
  ->2階層: GetClearTimeConvert, Type: function
1階層: GetTargetHandle, Type: function
1階層: Casual_Gamble, Type: table, contains:
  ->2階層: GetItemClassNamebyIndex, Type: function
  ->2階層: GetItemListCount, Type: function
  ->2階層: GetItemCountbyIndex, Type: function
  ->2階層: GetSilverCost, Type: function
  ->2階層: GetEndTime, Type: function
1階層: GetSklOverHeatResetTime, Type: function
1階層: friendly_fight, Type: table, contains:
  ->2階層: IsFriendlyFightState, Type: function
1階層: teambattleleauge, Type: table, contains:
  ->2階層: GetResultDetailDamage, Type: function
  ->2階層: GetTeamBattleLeagueDetailDamageCount, Type: function
  ->2階層: GetTeamBattleLeaugeResultMVPAID, Type: function
  ->2階層: GetResultDetailHeal, Type: function
  ->2階層: GetTeamBattleLeaugeResultMVPTeamID, Type: function
  ->2階層: GetTeamBattleLeaugeResultMVPDealAmount, Type: function
  ->2階層: GetTeamBattleLeaugeDetailHealCount, Type: function
  ->2階層: GetTeamBattleLeagueResultMyTeamID, Type: function
  ->2階層: GetTeamBattleLeagueResultCount, Type: function
1階層: colonyReward, Type: table, contains:
  ->2階層: GetRwardInfo, Type: function
  ->2階層: GetMyGuildRewardInfo, Type: function
  ->2階層: IsRewardState, Type: function
  ->2階層: GetRewardInfoListCountByType, Type: function
  ->2階層: InitColonyRewardItemTime, Type: function
  ->2階層: ReqRewardItem, Type: function
  ->2階層: ReqTaxInquireList, Type: function
  ->2階層: GetSizeChallengersRewardList, Type: function
  ->2階層: LoadRewardItemDate, Type: function
  ->2階層: SetRewardCompleteByType, Type: function
1階層: likeit, Type: table, contains:
  ->2階層: GetWhoLikeMeCount, Type: function
  ->2階層: AmILikeYou, Type: function
1階層: GetSkillMapIndex, Type: function
1階層: GetInvItemByType, Type: function
1階層: dps, Type: table, contains:
  ->2階層: SendStopDpsMsg, Type: function
  ->2階層: Get_targetDpsInfoSize, Type: function
  ->2階層: ReqStopDps, Type: function
  ->2階層: Get_skillDpsInfoByIndex, Type: function
  ->2階層: Get_skillDpsInfoSize, Type: function
  ->2階層: Clear_allDpsInfo, Type: function
  ->2階層: SendStartDpsMsg, Type: function
  ->2階層: Get_alldpsInfoByIndex, Type: function
  ->2階層: ReqStartDpsPacket, Type: function
  ->2階層: Clear_skillDpsInfo, Type: function
  ->2階層: Get_targetDpsInfoByIndex, Type: function
  ->2階層: Clear_targetDpsInfo, Type: function
  ->2階層: Get_allDpsInfoSize, Type: function
1階層: achieve, Type: table, contains:
  ->2階層: GetAchieveExchangeEventItemList, Type: function
  ->2階層: GetNextAchieveExchangeEventResetTime, Type: function
1階層: postBox, Type: table, contains:
  ->2階層: GetMessageByIndex, Type: function
  ->2階層: GetMessageRemainItemCountByID, Type: function
  ->2階層: GetMessageCount, Type: function
  ->2階層: GetMessageByID, Type: function
  ->2階層: GetTotalMessageCount, Type: function
1階層: tempUseItem, Type: table, contains:
  ->2階層: ProcessItemCheck, Type: function
  ->2階層: RemoveTempItemID, Type: function
  ->2階層: Clear, Type: function
  ->2階層: AddTempItemID, Type: function
1階層: housing, Type: table, contains:
  ->2階層: board, Type: table, contains:
    -->3階層: OpenBoard, Type: function
    -->3階層: OpenPost, Type: function
1階層: GetJobGradePC, Type: function
1階層: pcBang, Type: table, contains:
  ->2階層: GetPrevTotalRewardItemHour, Type: function
  ->2階層: GetConnectRewardItemName, Type: function
  ->2階層: GetTotalRewardItemName, Type: function
  ->2階層: GetPCBangTodayPoint, Type: function
  ->2階層: GetPCBangPoint, Type: function
  ->2階層: GetRentalItem, Type: function
  ->2階層: GetBuyCount, Type: function
  ->2階層: GetSellingListCount, Type: function
  ->2階層: GetGuideText, Type: function
  ->2階層: GetTime, Type: function
  ->2階層: GetSellingItem, Type: function
  ->2階層: GetQuarterResetTime, Type: function
  ->2階層: GetLeftBanner, Type: function
  ->2階層: GetRentalListCount, Type: function
  ->2階層: GetBottomBanner, Type: function
  ->2階層: GetDailyResetTime, Type: function
  ->2階層: GetNextTotalRewardItemHour, Type: function
1階層: skill, Type: table, contains:
  ->2階層: GetCommonSkillCount, Type: function
  ->2階層: ReqCommonSkillList, Type: function
  ->2階層: GetCommonSkillIDByIndex, Type: function
1階層: attendance, Type: table, contains:
  ->2階層: GetNeedToShow, Type: function
  ->2階層: GetAttendanceClassData, Type: function
  ->2階層: GetAttendanceData, Type: function
  ->2階層: GetReceiptData, Type: function
  ->2階層: GetLastRewardData, Type: function
1階層: GetGuestPageComment, Type: function
1階層: guildHouse, Type: table, contains:
  ->2階層: GetObjectByStrGuid, Type: function
1階層: GetInvItemByGuid, Type: function
1階層: colonywar, Type: table, contains:
  ->2階層: GetOccupationInfoByMapID, Type: function
  ->2階層: GetIsColonyWarMap, Type: function
  ->2階層: GetProgressState, Type: function
  ->2階層: RequestColonyWarEndTime, Type: function
  ->2階層: GetEndTime, Type: function
  ->2階層: payment, Type: table, contains:
    -->3階層: Clear, Type: function
    -->3階層: ReqColonyMarketFeePayment, Type: function
    -->3階層: GetCount, Type: function
    -->3階層: GetByIndex, Type: function
    -->3階層: Add, Type: function
  ->2階層: ReqReturnToCity, Type: function
  ->2階層: IsUpdatedEndTime, Type: function
  ->2階層: GetMyGuildPointInfo, Type: function
  ->2階層: GetOccupationInfoByGuildID, Type: function
  ->2階層: GetPointInfoByIndex, Type: function
  ->2階層: GetOccupationInfoByIndex, Type: function
  ->2階層: GetOccupationInfoCount, Type: function
1階層: GetPetFoodItemByInv, Type: function
1階層: reward, Type: table, contains:
  ->2階層: GetCurPickCount, Type: function
  ->2階層: GetReward, Type: function
  ->2階層: GetRewardCount, Type: function
  ->2階層: GetRewardInfo, Type: function
1階層: shop, Type: table, contains:
  ->2階層: AddBriquettingGuid, Type: function
  ->2階層: ClearBriquetting, Type: function
  ->2階層: RequestLoadShopBuyLimit, Type: function
  ->2階層: GetEventUserType, Type: function
  ->2階層: GetCurrentBuyLimitCount, Type: function
  ->2階層: RequestEventUserTypeInfo, Type: function
  ->2階層: GetUsedMedalTotal, Type: function
  ->2階層: RequestUsedMedalTotal, Type: function
  ->2階層: GetEventUserEndTime, Type: function
  ->2階層: GetShopPoint, Type: function
  ->2階層: ExecuteBriquetting, Type: function
  ->2階層: OpenShopLog, Type: function
1階層: AccountWarehouse, Type: table, contains:
  ->2階層: Clear, Type: function
  ->2階層: GetByIndex, Type: function
  ->2階層: GetCount, Type: function
  ->2階層: AddVisLog, Type: function
1階層: friends, Type: table, contains:
  ->2階層: GetFriendByIndex, Type: function
  ->2階層: GetFriendByAID, Type: function
  ->2階層: GetFriendCount, Type: function
  ->2階層: GetFriendByFamilyName, Type: function
  ->2階層: TestAddManyFriend, Type: function
1階層: GetForgeryRing1Item, Type: function
1階層: autoMacro, Type: table, contains:
  ->2階層: CreateTempMacros, Type: function
  ->2階層: GetTempSkillMacroCount, Type: function
  ->2階層: SetTempMacroCID, Type: function
  ->2階層: GetTempSkillMacroByType, Type: function
  ->2階層: CommitTempMacros, Type: function
  ->2階層: GetTempSkillMacroByIndex, Type: function
  ->2階層: CreateTempSkillMacroByPreset, Type: function
  ->2階層: RemoveTempSkillMacroByType, Type: function
1階層: guildState, Type: table, contains:
  ->2階層: SaveGuildBoard, Type: function
  ->2階層: ChangeGuildNeutralityState, Type: function
  ->2階層: GetGuildAssetLogByIndex, Type: function
  ->2階層: ReqGuildNeutralityAlaram, Type: function
  ->2階層: GetBoardCount, Type: function
  ->2階層: GetGuildAssetLogCount, Type: function
  ->2階層: ReqGuildAssetLog, Type: function
  ->2階層: GetGuildBoardByIndex, Type: function
1階層: colonytax, Type: table, contains:
  ->2階層: RemovePaymentByLogKey, Type: function
  ->2階層: ReqTaxHistoryList, Type: function
  ->2階層: GetPaymentByIndex, Type: function
  ->2階層: ReqTaxChequeSend, Type: function
  ->2階層: GetTaxCheque, Type: function
  ->2階層: GetTaxChequeByIndex, Type: function
  ->2階層: GetTaxHistoryCount, Type: function
  ->2階層: GetMyGuildTaxRateByIndex, Type: function
  ->2階層: IsEnabledColonyTaxReward, Type: function
  ->2階層: GetPaymentCount, Type: function
  ->2階層: GetTaxHistoryByIndex, Type: function
  ->2階層: GetColonyCityID, Type: function
  ->2階層: ReqTaxPaymentList, Type: function
  ->2階層: IsEnabledColonyTaxShop, Type: function
  ->2階層: ReqTaxPayment, Type: function
  ->2階層: GetTaxRateByIndex, Type: function
  ->2階層: ReqTaxRateSet, Type: function
  ->2階層: ReqTaxChequeList, Type: function
  ->2階層: GetTaxChequeCount, Type: function
  ->2階層: ClearSendList, Type: function
  ->2階層: AddSendList, Type: function
  ->2階層: GetColonyTaxRate, Type: function
  ->2階層: GetTaxRateCount, Type: function
1階層: config, Type: table, contains:
  ->2階層: IsMouseMode, Type: function
  ->2階層: SetMouseMode, Type: function
1階層: GetMyPageComment, Type: function
1階層: GetShopItemList, Type: function
1階層: GetHelpVecCount, Type: function
1階層: HaveSkillMap, Type: function
1階層: GetAbilityByGuid, Type: function
1階層: camp, Type: table, contains:
  ->2階層: RequestOpenFoodTable, Type: function
  ->2階層: GetCampHistoryCount, Type: function
  ->2階層: GetFoodTableHistoryCount, Type: function
  ->2階層: RequestBuildFoodTable, Type: function
  ->2階層: GetFoodHistoryByIndex, Type: function
  ->2階層: GetCurrentCampInfo, Type: function
  ->2階層: GetCampHistoryByIndex, Type: function
  ->2階層: GetCurrentTableInfo, Type: function
1階層: serverState, Type: table, contains:
  ->2階層: ZONE_INSTANCE, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
      ---->4階層: userdata: 00000000F26859A0, Type: userdata
      ---->4階層: userdata: 00000000F26859B0, Type: userdata
      ---->4階層: userdata: 00000000F26859C0, Type: userdata
      ---->4階層: userdata: 00000000F2685990, Type: userdata
      ---->4階層: userdata: 00000000F26859D0, Type: userdata
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: mapID, Type: function
      ---->4階層: maxCount, Type: function
      ---->4階層: pcCount, Type: function
      ---->4階層: channel, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: mapID, Type: function
      ---->4階層: maxCount, Type: function
      ---->4階層: pcCount, Type: function
      ---->4階層: channel, Type: function
  ->2階層: GetZoneInst, Type: function
  ->2階層: GetMap, Type: function
  ->2階層: GetMaxPCCount, Type: function
  ->2階層: MAP, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: NeedToCheckUpdate, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
      ---->4階層: userdata: 00000000E9BFBA60, Type: userdata
    -->3階層: .set, Type: table, contains:
      ---->4階層: mapID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetZoneInstByIndex, Type: function
    -->3階層: GetZoneInstCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: mapID, Type: function
1階層: ancient, Type: table, contains:
  ->2階層: SORT_BY_NAME, Type: number
  ->2階層: SORT_BY_RARITY, Type: number
  ->2階層: GetAncientCardBySlot, Type: function
  ->2階層: SORT_BY_LEVEL, Type: number
  ->2階層: SortAncientCard, Type: function
  ->2階層: GetAncientCardCount, Type: function
  ->2階層: SORT_BY_STARRANK, Type: number
  ->2階層: ANCIENT_MONSTER, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: MHP, Type: function
      ---->4階層: starrank, Type: function
      ---->4階層: slot, Type: function
      ---->4階層: classID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: MHP, Type: function
      ---->4階層: starrank, Type: function
      ---->4階層: slot, Type: function
      ---->4階層: classID, Type: function
  ->2階層: GetAncientCardByGuid, Type: function
  ->2階層: GetMonsterByHandle, Type: function
  ->2階層: GetAncientCardByIndex, Type: function
1階層: GetOtherPCFishingItemBag, Type: function
1階層: ResetTargetBossHandle, Type: function
1階層: mapFog, Type: table, contains:
  ->2階層: NeedUpdateWorldMap, Type: function
1階層: playHistory, Type: table, contains:
  ->2階層: ReqDataRollBack, Type: function
  ->2階層: ReqPlayHistory, Type: function
  ->2階層: GetHistoryRespec, Type: function
  ->2階層: GetHistoryByIndex, Type: function
  ->2階層: GetHistoryCurPage, Type: function
  ->2階層: GetHistoryTotalCount, Type: function
  ->2階層: GetHistoryCount, Type: function
1階層: GetEtcItemList, Type: function
1階層: market, Type: table, contains:
  ->2階層: GetRecipeSearchByIndex, Type: function
  ->2階層: GetCabinetItemByItemObjID, Type: function
  ->2階層: GetRecipeSearchPage, Type: function
  ->2階層: ClearItems, Type: function
  ->2階層: GetItemByMarketID, Type: function
  ->2階層: GetTotalCount, Type: function
  ->2階層: GetCabinetItemByItemID, Type: function
  ->2階層: SaveCategoryConfig, Type: function
  ->2階層: ClearRecipeSearchList, Type: function
  ->2階層: GetRecipeSearchItemByMarketID, Type: function
  ->2階層: DeleteCategoryConfig, Type: function
  ->2階層: GetCategoryConfig, Type: function
  ->2階層: GetItemCount, Type: function
  ->2階層: GetCabinetItemCount, Type: function
  ->2階層: GetCabinetItemByIndex, Type: function
  ->2階層: GetRecipeSearchItemCount, Type: function
  ->2階層: GetCurPage, Type: function
  ->2階層: GetRecipeSearchCount, Type: function
  ->2階層: GetItemByIndex, Type: function
  ->2階層: GetItemByItemID, Type: function
1階層: otherPC, Type: table, contains:
  ->2階層: INFO, Type: table, contains:
    -->3階層: GetOtherpcAdventureBookRanking, Type: function
    -->3階層: GetRepreJobName, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: GetAchieve, Type: function
    -->3階層: GetHandleVal, Type: function
    -->3階層: GetAchieveListCnt, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetJobInfoByIndex, Type: function
    -->3階層: GetAppearance, Type: function
    -->3階層: GetJobCount, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: GetAchieveList, Type: function
    -->3階層: __sub, Type: function
    -->3階層: GetIconInfo, Type: function
    -->3階層: GetAge, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: partyMatchMainReason, Type: function
      ---->4階層: achieveCount, Type: function
      ---->4階層: likeMeCount, Type: function
      ---->4階層: mapID, Type: function
      ---->4階層: circle, Type: function
      ---->4階層: channel, Type: function
    -->3階層: GetEquipList, Type: function
    -->3階層: GetAID, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
      ---->4階層: userdata: 00000000BA1ED670, Type: userdata
    -->3階層: GetCID, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetETCObject, Type: function
    -->3階層: GetObject, Type: function
    -->3階層: GetRepreJob, Type: function
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: partyMatchMainReason, Type: function
      ---->4階層: achieveCount, Type: function
      ---->4階層: likeMeCount, Type: function
      ---->4階層: mapID, Type: function
      ---->4階層: circle, Type: function
      ---->4階層: channel, Type: function
  ->2階層: GetByFamilyName, Type: function
  ->2階層: GetItemByGuid, Type: function
  ->2階層: GetByStrCID, Type: function
  ->2階層: GetByStrAID, Type: function
1階層: GetWarehouseItemByType, Type: function
1階層: GetWarehouseItemByGuid, Type: function
1階層: chat, Type: table, contains:
  ->2階層: GetMainFramePopupConfigsSize, Type: function
  ->2階層: GetMainFramePopupConfigValue, Type: function
  ->2階層: ChangeFontToAllPopupFrame, Type: function
  ->2階層: GetRoomConfigColorType, Type: function
  ->2階層: DoUnFoldRoom, Type: function
  ->2階層: UpdateMainFramePopupConfig, Type: function
  ->2階層: SetRoomConfigTitle, Type: function
  ->2階層: GetTabConfigValueByIndex, Type: function
  ->2階層: MSG, Type: table, contains:
    -->3階層: __lt, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: GetFrom, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetID, Type: function
    -->3階層: GetMsg, Type: function
    -->3階層: __le, Type: function
    -->3階層: GetTime, Type: function
  ->2階層: AddMainFramePopupConfig, Type: function
  ->2階層: SetShowPopup, Type: function
  ->2階層: DoFoldRoom, Type: function
  ->2階層: CastChatMsg, Type: function
  ->2階層: SetChatUIOpacity, Type: function
  ->2階層: GetTabConfigsSize, Type: function
  ->2階層: GetByStringID, Type: function
  ->2階層: GetChatUIFontSize, Type: function
  ->2階層: SetTabIndex, Type: function
  ->2階層: SetRoomConfigColorType, Type: function
  ->2階層: AddTabConfig, Type: function
  ->2階層: SetRoomConfigPos, Type: function
  ->2階層: GetRoomConfigTitle, Type: function
  ->2階層: GetNewGroupChatDefName, Type: function
  ->2階層: RemoveMainFramePopupConfig, Type: function
  ->2階層: SetTabConfigByIndex, Type: function
  ->2階層: GetChatUIOpacity, Type: function
  ->2階層: CHAT_GROUP, Type: table, contains:
    -->3階層: GetRoomType, Type: function
    -->3階層: __call, Type: function
    -->3階層: __index, Type: function
    -->3階層: GetGuid, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __eq, Type: function
    -->3階層: IsFriendWhisperRoom, Type: function
    -->3階層: __sub, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: IsMemberOnline, Type: function
    -->3階層: GetRoomName, Type: function
    -->3階層: GetWhisperTargetName, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: GetNewMessageCount, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: GetMember, Type: function
    -->3階層: GetLastestMsgTime, Type: function
    -->3階層: GetMemberCount, Type: function
    -->3階層: __le, Type: function
    -->3階層: __lt, Type: function
  ->2階層: SetRoomConfigFoldPos, Type: function
  ->2階層: SetChatUIFontSize, Type: function
  ->2階層: InsertRoomConfig, Type: function
  ->2階層: GetGroupChatNotReadMsgCount, Type: function
  ->2階層: GetLastUpdatedChatGroup, Type: function
1階層: GetJoinMGame, Type: function
1階層: pet, Type: table, contains:
  ->2階層: GetPetInfoVec, Type: function
  ->2階層: GetPetGuidByHandle, Type: function
  ->2階層: GetPetByType, Type: function
  ->2階層: GetSummonedPet, Type: function
  ->2階層: GetPetCount, Type: function
  ->2階層: GetPetByGUID, Type: function
  ->2階層: GetPetInfoByIndex, Type: function
  ->2階層: GetPetTotalCount, Type: function
  ->2階層: GetPetEquipObjByGuid, Type: function
1階層: GetSkill, Type: function
1階層: mgame, Type: table, contains:
  ->2階層: GetCurrentMGameName, Type: function
  ->2階層: GetStageQuest, Type: function
  ->2階層: GetMGamePositionCount, Type: function
  ->2階層: ClearMGamePosition, Type: function
  ->2階層: STAGE_INST_INFO_C, Type: table, contains:
    -->3階層: __sub, Type: function
    -->3階層: __lt, Type: function
    -->3階層: __newindex, Type: function
    -->3階層: __call, Type: function
    -->3階層: __eq, Type: function
    -->3階層: tolua_ubox, Type: table, contains:
    -->3階層: __index, Type: function
    -->3階層: .set, Type: table, contains:
      ---->4階層: isCompleted, Type: function
    -->3階層: __div, Type: function
    -->3階層: __gc, Type: function
    -->3階層: __mul, Type: function
    -->3階層: __add, Type: function
    -->3階層: __name, Type: string
    -->3階層: __le, Type: function
    -->3階層: .get, Type: table, contains:
      ---->4階層: isCompleted, Type: function
  ->2階層: GetMGamePosition, Type: function
  ->2階層: GetPVPAdditionalInfo, Type: function
  ->2階層: GetStageQuestList, Type: function
  ->2階層: GetStageInst, Type: function
  ->2階層: GetMGamePositionByIndex, Type: function
  ->2階層: AddMGamePosition, Type: function
1階層: GetUserConfig, Type: function
1階層: dbgUI, Type: table, contains:
  ->2階層: GetColCount, Type: function
  ->2階層: GetScpFormat, Type: function
  ->2階層: GetRowCount, Type: function
  ->2階層: GetText, Type: function
1階層: party, Type: table, contains:
  ->2階層: GetPartyCompetitionStates, Type: function
  ->2階層: AcceptUsePartyMemberSkill, Type: function
  ->2階層: GetMyWorldIDStr, Type: function
  ->2階層: GetAllMemberCount, Type: function
  ->2階層: IsPossibleRegistGuildEmblem, Type: function
  ->2階層: GetAlivePartyMemberList, Type: function
  ->2階層: RequestMoveToCamp, Type: function
  ->2階層: GetPartyCompetitionJoinState, Type: function
  ->2階層: GetParticipantList, Type: function
  ->2階層: IsLeader, Type: function
  ->2階層: GetPartyMemberList, Type: function
  ->2階層: GetPartyMemberLevelAverage, Type: function
  ->2階層: ClearSkillTargetList, Type: function
  ->2階層: GetGuildNeutraltyRaminTime, Type: function
  ->2階層: DeleteGuildEmblem, Type: function
  ->2階層: GetPartyMemberInfoByName, Type: function
  ->2階層: RegisterGuildEmblem, Type: function
  ->2階層: RegisterGuildBanner, Type: function
  ->2階層: GetGuildPageHeight, Type: function
  ->2階層: RejectParticipant, Type: function
  ->2階層: ReqMemberLogoutTime, Type: function
  ->2階層: GetSortedPartyMemberList, Type: function
  ->2階層: GetPartyMemberListbyPage, Type: function
  ->2階層: GetAliveMemberCount, Type: function
  ->2階層: ReqGuildAsset, Type: function
  ->2階層: GetPartyInfo, Type: function
  ->2階層: GetHowOldPartyCreated, Type: function
  ->2階層: GetMyPartyObj, Type: function
  ->2階層: EraseInvalidParticipant, Type: function
  ->2階層: GetOnlineMemberCount, Type: function
  ->2階層: GetOnlinePartyMemberListbyPage, Type: function
  ->2階層: IsValidGuildEmblemImage, Type: function
  ->2階層: GetPartyCompetitionStartWaitSecond, Type: function
  ->2階層: GetEmblemName, Type: function
  ->2階層: GetOnlinePartyMemberList, Type: function
  ->2階層: IsValidGuildBannerImage, Type: function
  ->2階層: GetPartyMemberInfoByAID, Type: function
  ->2階層: IsRegisteredEmblem, Type: function
  ->2階層: RegisterGuildPage, Type: function
  ->2階層: AddSkillTarget, Type: function
  ->2階層: ReqUsePartyMemberSkill, Type: function
1階層: GetMissionPCInfo, Type: function
1階層: GetSessionByCID, Type: function
1階層: SwapWarehouseItem, Type: function
1階層: GetInvItemSortedList, Type: function
1階層: ResetSkillMapGroup, Type: function
1階層: inventory, Type: table, contains:
  ->2階層: ReqTrustPoint, Type: function
  ->2階層: ReqMarketTradeLimitAmount, Type: function
  ->2階層: GetAccountWareHouseLimitAmount, Type: function
  ->2階層: GetTrustPointByParam, Type: function
  ->2階層: ReqAccountWareHouseLimitAmount, Type: function
  ->2階層: GetCurMarketTradeAmount, Type: function
  ->2階層: IsSatisfyTrustParam, Type: function
  ->2階層: SetInventoryLock, Type: function
  ->2階層: SendLockItem, Type: function
  ->2階層: GetMarketLimitAmount, Type: function
  ->2階層: GetTrustInfoCriteria, Type: function
  ->2階層: GetInventoryLock, Type: function
1階層: world, Type: table, contains:
  ->2階層: GetFieldBossMapNameByIndex, Type: function
  ->2階層: GetExistFieldBossCount, Type: function
  ->2階層: IsIntegrateServer, Type: function
  ->2階層: IsDungeon, Type: function
  ->2階層: IsIntegrateIndunServer, Type: function
  ->2階層: GetFieldBossNameByIndex, Type: function
  ->2階層: SetBGMGroup, Type: function
  ->2階層: GetServerJadduryRate, Type: function
  ->2階層: IsDirectionMode, Type: function
1階層: ClearVirtualSkillList, Type: function
1階層: GetVirtualSkillMapCount, Type: function
1階層: CheckOpenInvCnt, Type: function
1階層: GetMapID, Type: function
1階層: ReqAchieveReward, Type: function
1階層: GetMainSession, Type: function
1階層: GetJobGrade, Type: function
1階層: GetMapFogList, Type: function
1階層: GetInvItemList, Type: function
1階層: AddRecipeInfo, Type: function
1階層: CopyTempItemID, Type: function
1階層: GetMySession, Type: function
1階層: GetEquipItemByType, Type: function
1階層: GetCurrentMapProp, Type: function
1階層: AddSellMode, Type: function
1階層: GetEquipItemList, Type: function
1階層: GetStatAvg, Type: function
1階層: RemoveItemID, Type: function
1階層: SetUserConfig, Type: function
1階層: GetAbility, Type: function
1階層: GetEtcItemByGuid, Type: function
```