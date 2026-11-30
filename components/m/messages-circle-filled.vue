<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qwdp_4b2j.css';
import '../../css/p/pojv_sndp.css';
import '../../css/y/ydthh2bft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qwdp_4b2j"/><path class="pojv_sndp"/><path class="ydthh2bft"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:messages-circle-filled" /></template>
