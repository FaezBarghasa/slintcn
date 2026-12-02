---
okf_version: "0.2"
type: Module
title: microui
description: Copyright (c) 2024 rxi
resource: referrence/microui/src/microui.c
tags:
  - "lang:c"
  - "type:Module"
  - "module:referrence"
  - "domain:microui"
  - "git:branch:master"
  - "git:repo:slintcn"
timestamp: "2026-08-02T09:09:10Z"
concept_id: referrence/microui/src/microui_1
language: c
---

# microui

Copyright (c) 2024 rxi

## Docstring

Copyright (c) 2024 rxi
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.

## Relationships

| Type | Target |
|------|--------|
| related | [mu_vec2](/referrence/microui/src/microui/mu_vec2.md) |
| related | [mu_rect](/referrence/microui/src/microui/mu_rect.md) |
| related | [mu_color](/referrence/microui/src/microui/mu_color.md) |
| related | [expand_rect](/referrence/microui/src/microui/expand_rect.md) |
| related | [intersect_rects](/referrence/microui/src/microui/intersect_rects.md) |
| related | [rect_overlaps_vec2](/referrence/microui/src/microui/rect_overlaps_vec2.md) |
| related | [draw_frame](/referrence/microui/src/microui/draw_frame.md) |
| related | [mu_init](/referrence/microui/src/microui/mu_init.md) |
| related | [mu_begin](/referrence/microui/src/microui/mu_begin.md) |
| related | [compare_zindex](/referrence/microui/src/microui/compare_zindex.md) |
| related | [mu_end](/referrence/microui/src/microui/mu_end.md) |
| related | [mu_set_focus](/referrence/microui/src/microui/mu_set_focus.md) |
| related | [hash](/referrence/microui/src/microui/hash.md) |
| related | [mu_get_id](/referrence/microui/src/microui/mu_get_id.md) |
| related | [mu_push_id](/referrence/microui/src/microui/mu_push_id.md) |
| related | [mu_pop_id](/referrence/microui/src/microui/mu_pop_id.md) |
| related | [mu_push_clip_rect](/referrence/microui/src/microui/mu_push_clip_rect.md) |
| related | [mu_pop_clip_rect](/referrence/microui/src/microui/mu_pop_clip_rect.md) |
| related | [mu_get_clip_rect](/referrence/microui/src/microui/mu_get_clip_rect.md) |
| related | [mu_check_clip](/referrence/microui/src/microui/mu_check_clip.md) |
| related | [push_layout](/referrence/microui/src/microui/push_layout.md) |
| related | [get_layout(mu_Context *ctx)](/referrence/microui/src/microui/get_layout_mu_Context__ctx.md) |
| related | [pop_container](/referrence/microui/src/microui/pop_container.md) |
| related | [mu_get_current_container(mu_Context *ctx)](/referrence/microui/src/microui/mu_get_current_container_mu_Context__ctx.md) |
| related | [get_container(mu_Context *ctx, mu_Id id, int opt)](/referrence/microui/src/microui/get_container_mu_Context__ctx__mu_Id_id__int_opt.md) |
| related | [mu_get_container(mu_Context *ctx, const char *name)](/referrence/microui/src/microui/mu_get_container_mu_Context__ctx__const_char__name.md) |
| related | [mu_bring_to_front](/referrence/microui/src/microui/mu_bring_to_front.md) |
| related | [mu_pool_init](/referrence/microui/src/microui/mu_pool_init.md) |
| related | [mu_pool_get](/referrence/microui/src/microui/mu_pool_get.md) |
| related | [mu_pool_update](/referrence/microui/src/microui/mu_pool_update.md) |
| related | [mu_input_mousemove](/referrence/microui/src/microui/mu_input_mousemove.md) |
| related | [mu_input_mousedown](/referrence/microui/src/microui/mu_input_mousedown.md) |
| related | [mu_input_mouseup](/referrence/microui/src/microui/mu_input_mouseup.md) |
| related | [mu_input_scroll](/referrence/microui/src/microui/mu_input_scroll.md) |
| related | [mu_input_keydown](/referrence/microui/src/microui/mu_input_keydown.md) |
| related | [mu_input_keyup](/referrence/microui/src/microui/mu_input_keyup.md) |
| related | [mu_input_text](/referrence/microui/src/microui/mu_input_text.md) |
| related | [mu_push_command(mu_Context *ctx, int type, int size)](/referrence/microui/src/microui/mu_push_command_mu_Context__ctx__int_type__int_size.md) |
| related | [mu_next_command](/referrence/microui/src/microui/mu_next_command.md) |
| related | [push_jump(mu_Context *ctx, mu_Command *dst)](/referrence/microui/src/microui/push_jump_mu_Context__ctx__mu_Command__dst.md) |
| related | [mu_set_clip](/referrence/microui/src/microui/mu_set_clip.md) |
| related | [mu_draw_rect](/referrence/microui/src/microui/mu_draw_rect.md) |
| related | [mu_draw_box](/referrence/microui/src/microui/mu_draw_box.md) |
| related | [mu_draw_text](/referrence/microui/src/microui/mu_draw_text.md) |
| related | [mu_draw_icon](/referrence/microui/src/microui/mu_draw_icon.md) |
| related | [mu_layout_begin_column](/referrence/microui/src/microui/mu_layout_begin_column.md) |
| related | [mu_layout_end_column](/referrence/microui/src/microui/mu_layout_end_column.md) |
| related | [mu_layout_row](/referrence/microui/src/microui/mu_layout_row.md) |
| related | [mu_layout_width](/referrence/microui/src/microui/mu_layout_width.md) |
| related | [mu_layout_height](/referrence/microui/src/microui/mu_layout_height.md) |
| related | [mu_layout_set_next](/referrence/microui/src/microui/mu_layout_set_next.md) |
| related | [mu_layout_next](/referrence/microui/src/microui/mu_layout_next.md) |
| related | [in_hover_root](/referrence/microui/src/microui/in_hover_root.md) |
| related | [mu_draw_control_frame](/referrence/microui/src/microui/mu_draw_control_frame.md) |
| related | [mu_draw_control_text](/referrence/microui/src/microui/mu_draw_control_text.md) |
| related | [mu_mouse_over](/referrence/microui/src/microui/mu_mouse_over.md) |
| related | [mu_update_control](/referrence/microui/src/microui/mu_update_control.md) |
| related | [mu_text](/referrence/microui/src/microui/mu_text.md) |
| related | [mu_label](/referrence/microui/src/microui/mu_label.md) |
| related | [mu_button_ex](/referrence/microui/src/microui/mu_button_ex.md) |
| related | [mu_checkbox](/referrence/microui/src/microui/mu_checkbox.md) |
| related | [mu_textbox_raw](/referrence/microui/src/microui/mu_textbox_raw.md) |
| related | [number_textbox](/referrence/microui/src/microui/number_textbox.md) |
| related | [mu_textbox_ex](/referrence/microui/src/microui/mu_textbox_ex.md) |
| related | [mu_slider_ex](/referrence/microui/src/microui/mu_slider_ex.md) |
| related | [mu_number_ex](/referrence/microui/src/microui/mu_number_ex.md) |
| related | [header](/referrence/microui/src/microui/header.md) |
| related | [mu_header_ex](/referrence/microui/src/microui/mu_header_ex.md) |
| related | [mu_begin_treenode_ex](/referrence/microui/src/microui/mu_begin_treenode_ex.md) |
| related | [mu_end_treenode](/referrence/microui/src/microui/mu_end_treenode.md) |
| related | [scrollbars](/referrence/microui/src/microui/scrollbars.md) |
| related | [push_container_body](/referrence/microui/src/microui/push_container_body.md) |
| related | [begin_root_container](/referrence/microui/src/microui/begin_root_container.md) |
| related | [end_root_container](/referrence/microui/src/microui/end_root_container.md) |
| related | [mu_begin_window_ex](/referrence/microui/src/microui/mu_begin_window_ex.md) |
| related | [mu_end_window](/referrence/microui/src/microui/mu_end_window.md) |
| related | [mu_open_popup](/referrence/microui/src/microui/mu_open_popup.md) |
| related | [mu_begin_popup](/referrence/microui/src/microui/mu_begin_popup.md) |
| related | [mu_end_popup](/referrence/microui/src/microui/mu_end_popup.md) |
| related | [mu_begin_panel_ex](/referrence/microui/src/microui/mu_begin_panel_ex.md) |
| related | [mu_end_panel](/referrence/microui/src/microui/mu_end_panel.md) |
