<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nr2jjs_0n.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/e/eaoya00dz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nr2jjs_0n"/><path class="sxs-rfblv"/><path class="eaoya00dz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:droplet-off" /></template>
