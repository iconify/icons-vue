<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/norwr7gif.css';
import '../../css/k/k_rgknldw.css';
import '../../css/s/sxs-rfblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="norwr7gif"/><path class="k_rgknldw"/><path class="sxs-rfblv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:star-off" /></template>
