<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lf9itvz3f.css';
import '../../css/j/jraeqt6pe.css';
import '../../css/c/clk5k7cfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lf9itvz3f"/><path class="jraeqt6pe wm-a"/><path class="clk5k7cfm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:send-to-back-duo" /></template>
