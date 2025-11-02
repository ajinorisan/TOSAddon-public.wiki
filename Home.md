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