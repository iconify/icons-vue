<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mrq_8jxcc.css';
import '../../css/m/mqww4uboc.css';
import '../../css/o/ojewnjtlx.css';
import '../../css/s/sd-l97k9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="mrq_8jxcc"/><path class="mqww4uboc"/><line x1="8.5" x2="8.5" y1="14.75" y2="17.25"/><path class="ojewnjtlx"/><circle class="sd-l97k9e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:access-request" /></template>
