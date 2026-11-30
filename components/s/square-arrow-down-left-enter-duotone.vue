<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xx14ddcou.css';
import '../../css/w/wuiuqcb-u.css';
import '../../css/v/vdtn3ubxv.css';
import '../../css/v/v75cyxw8w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xx14ddcou"/><path class="wuiuqcb-u"/><path class="vdtn3ubxv"/><path class="v75cyxw8w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-down-left-enter-duotone" /></template>
