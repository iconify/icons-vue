<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n7y6ulbsm.css';
import '../../css/s/s_0ow1bgw.css';
import '../../css/e/esyjtm_0d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n7y6ulbsm"/><path class="s_0ow1bgw"/><path class="n7y6ulbsm"/><path class="esyjtm_0d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ghost-duotone" /></template>
