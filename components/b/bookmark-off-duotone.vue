<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cpy-b-baf.css';
import '../../css/e/eft8z1b5u.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/r/rnh7ambao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cpy-b-baf"/><path class="eft8z1b5u"/><path class="sxs-rfblv"/><path class="rnh7ambao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bookmark-off-duotone" /></template>
