# roblox
roblox Android 
from kivy.config import Config
Config.set("graphics", "fullscreen", "auto")

from kivy.app import App
from kivy.core.window import Window
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button
from kivy.utils import get_color_from_hex

Window.clearcolor = get_color_from_hex("#050505")


class RobloxDemo(App):
    title = "Roblox Demo"

    def build(self):
        self.exit_prompt = False

        root = BoxLayout(
            orientation="vertical",
            padding=[28, 40, 28, 30],
            spacing=18
        )

        root.add_widget(Label(
            text="[b]ROBLOX[/b]",
            markup=True,
            font_size="42sp",
            color=get_color_from_hex("#FF2525"),
            size_hint=(1, 0.30)
        ))

        root.add_widget(Label(
            text="[b]ВВЕДИТЕ ПАРОЛЬ[/b]",
            markup=True,
            font_size="24sp",
            color=get_color_from_hex("#FF2525"),
            size_hint=(1, 0.16)
        ))

        self.password = TextInput(
            hint_text="Пароль",
            password=True,
            multiline=False,
            halign="center",
            font_size="24sp",
            foreground_color=(1, 0.25, 0.25, 1),
            background_color=(0.10, 0.10, 0.10, 1),
            cursor_color=(1, 0.2, 0.2, 1),
            size_hint=(1, 0.16)
        )
        root.add_widget(self.password)

        self.status = Label(
            text="УЧЕБНАЯ ДЕМОНСТРАЦИЯ",
            font_size="15sp",
            color=get_color_from_hex("#FF4545"),
            size_hint=(1, 0.16)
        )
        root.add_widget(self.status)

        check_button = Button(
            text="ПРОВЕРИТЬ",
            font_size="19sp",
            color=(1, 1, 1, 1),
            background_normal="",
            background_color=get_color_from_hex("#B31313"),
            size_hint=(1, 0.17)
        )
        check_button.bind(on_press=self.check_password)
        root.add_widget(check_button)

        Window.bind(on_keyboard=self.on_keyboard)
        return root

    def check_password(self, *_):
        if self.password.text == "333":
            self.status.text = "ДОСТУП РАЗРЕШЁН"
            self.status.color = (0.2, 1, 0.3, 1)
            self.password.text = ""
            self.exit_prompt = True
            self.stop()
        else:
            self.status.text = "НЕВЕРНЫЙ ПАРОЛЬ"
            self.password.text = ""

    def on_keyboard(self, window, key, *args):
        # Android Back / Escape asks for the demo password.
        if key in (27, 1001):
            self.status.text = "ДЛЯ ВЫХОДА ВВЕДИТЕ ПАРОЛЬ"
            self.password.text = ""
            self.password.focus = True
            return True
        return False


if __name__ == "__main__":
    RobloxDemo().run()