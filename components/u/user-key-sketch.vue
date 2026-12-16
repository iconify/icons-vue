<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fdtjcsl5p.css';
import '../../css/w/wj0bafbya.css';
import '../../css/e/epljghyqo.css';
import '../../css/m/mr4htebpu.css';
import '../../css/g/g-f8jso9b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fdtjcsl5p"/><path class="wj0bafbya wm-k"/><path class="epljghyqo wm-s"/><path class="mr4htebpu wm-k"/><path class="g-f8jso9b wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:user-key-sketch" /></template>
