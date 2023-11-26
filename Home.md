雑に書いていく。基本的に自分用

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

```
if tostring(GET_REQ_TOOLTIP(obj)) == "헤어 코스튬1" or "헤어 코스튬" or
            "@dicID_^*$ITEM_20151224_008698$*^" and tostring(ctrl:GetName()) == "Hairslot1" then

elseif tostring(GET_REQ_TOOLTIP(obj)) == "헤어 코스튬2" or "@dicID_^*$ITEM_20151224_008699$*^" and
            tostring(ctrl:GetName()) == "Hairslot2" then

elseif tostring(GET_REQ_TOOLTIP(obj)) == "헤어 코스튬3" or "@dicID_^*$ITEM_20151224_008700$*^" and
            tostring(ctrl:GetName()) == "Hairslot3" then
```