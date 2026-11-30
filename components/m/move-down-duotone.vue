<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yk7nm0bjv.css';
import '../../css/r/rqk6dgk1s.css';
import '../../css/u/u9hd6x-ea.css';
import '../../css/d/dxon-mtqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yk7nm0bjv"/><path class="rqk6dgk1s"/><path class="u9hd6x-ea"/><path class="dxon-mtqm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-down-duotone" /></template>
