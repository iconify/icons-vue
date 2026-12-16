<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c3b96qjhw.css';
import '../../css/k/kp46a-bfm.css';
import '../../css/i/ic6h_cb3e.css';
import '../../css/v/vp3_m3b5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="c3b96qjhw"/><path class="kp46a-bfm wm-a"/><path class="ic6h_cb3e wm-a"/><path class="vp3_m3b5w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-badge-duo" /></template>
