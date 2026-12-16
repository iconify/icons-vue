<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nbbszx4tk.css';
import '../../css/v/v2p5_64xd.css';
import '../../css/d/dtxcuvzri.css';
import '../../css/i/i3rpwm_tr.css';
import '../../css/d/dfw4rxbww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nbbszx4tk wm-a"/><path class="v2p5_64xd wm-a"/><path class="dtxcuvzri wm-k"/><path class="i3rpwm_tr wm-k"/><path class="dfw4rxbww wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ham-duo" /></template>
