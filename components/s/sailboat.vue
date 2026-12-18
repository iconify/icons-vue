<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rd53s17yc.css';
import '../../css/m/mhuyvwsfb.css';
import '../../css/f/fi_8f_r8d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rd53s17yc"/><path class="mhuyvwsfb"/><path class="fi_8f_r8d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:sailboat" /></template>
