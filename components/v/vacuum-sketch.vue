<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kdtifgbaq.css';
import '../../css/x/xiopowbui.css';
import '../../css/z/zg83s_bku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kdtifgbaq wm-k"/><path class="wm-k xiopowbui"/><path class="wm-a zg83s_bku"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:vacuum-sketch" /></template>
