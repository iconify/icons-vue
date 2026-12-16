<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yewt6ebkj.css';
import '../../css/l/l_pwxcbqx.css';
import '../../css/v/vaxpdgbpl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k yewt6ebkj"/><path class="l_pwxcbqx wm-a"/><path class="vaxpdgbpl wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-scan" /></template>
