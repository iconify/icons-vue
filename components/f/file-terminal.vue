<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/i16e557bc.css';
import '../../css/v/vbvl2nb0b.css';
import '../../css/y/yr1zxnv1e.css';
import '../../css/q/qixjxoxmq.css';
import '../../css/u/u7l_q6bhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="i16e557bc wm-k"/><path class="vbvl2nb0b wm-shine"/><path class="wm-shine yr1zxnv1e"/><path class="qixjxoxmq wm-shine"/><path class="u7l_q6bhh wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:file-terminal" /></template>
