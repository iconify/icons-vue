<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o7yxvugpl.css';
import '../../css/d/d4p05yblq.css';
import '../../css/r/rgb838_nc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o7yxvugpl wm-a"/><path class="d4p05yblq wm-k"/><path class="rgb838_nc wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:move-diagonal-sketch" /></template>
