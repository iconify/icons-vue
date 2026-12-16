<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j6m1zeb8u.css';
import '../../css/x/xu8qj5_eo.css';
import '../../css/m/m--nk_bbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j6m1zeb8u wm-k"/><path class="wm-k xu8qj5_eo"/><circle class="m--nk_bbm wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:worm-duo" /></template>
