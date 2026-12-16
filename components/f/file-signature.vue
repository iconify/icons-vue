<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/s/s9uhgdcmr.css';
import '../../css/z/z-er2pbvi.css';
import '../../css/b/but1wwbrp.css';
import '../../css/m/megbwxwah.css';
import '../../css/u/u7l_q6bhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="s9uhgdcmr wm-k"/><path class="wm-shine z-er2pbvi"/><path class="but1wwbrp wm-shine"/><path class="megbwxwah wm-shine"/><path class="u7l_q6bhh wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:file-signature" /></template>
