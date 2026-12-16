<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/e282uuxui.css';
import '../../css/v/vk86y5pxk.css';
import '../../css/k/komqgq6oy.css';
import '../../css/u/uqow6-bbe.css';
import '../../css/x/xpns48clx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="e282uuxui wm-k"/><path class="vk86y5pxk wm-k"/><path class="komqgq6oy wm-a"/><path class="uqow6-bbe wm-a"/><path class="wm-s xpns48clx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avatar-monster-fluffy-sketch" /></template>
