#Requires AutoHotkey v2.0
#SingleInstance Force

PgUp::Rotate(1, 1) ; 1 is the monitor, 1 is Vertical
PgDn::Rotate(1, 0) ; 1 is the monitor, 0 is Landscape

Rotate(ID, Side) {
    d := Buffer(220, 0), NumPut("UShort", 220, d, 68)
    if DllCall("EnumDisplaySettingsW", "Str", "\\.\DISPLAY" ID+1, "Int", -1, "Ptr", d) {
        if (Mod(NumGet(d, 84, "Int"), 2) != Mod(Side, 2)) {
            w := NumGet(d, 172, "UInt"), h := NumGet(d, 176, "UInt")
            NumPut("UInt", h, d, 172), NumPut("UInt", w, d, 176)
        }
        NumPut("Int", Side, d, 84)
        DllCall("ChangeDisplaySettingsExW", "Str", "\\.\DISPLAY" ID+1, "Ptr", d, "Ptr", 0, "UInt", 0, "Ptr", 0)
    }
}