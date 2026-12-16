<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iyb0o3t9c.css';
import '../../css/k/kqwrqn37g.css';
import '../../css/k/k_a2y7jsz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iyb0o3t9c wm-k"/><path class="kqwrqn37g wm-a"/><path class="k_a2y7jsz wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:alpana-sketch" /></template>
