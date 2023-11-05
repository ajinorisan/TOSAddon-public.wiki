Welcome to the TOSAddon-public wiki!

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

