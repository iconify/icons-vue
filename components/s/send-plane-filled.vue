<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/s/srtw6ce4t.css';
import '../../css/w/wngq-bchh.css';
import '../../css/l/lua71hbvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGBEjyPrWf" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="srtw6ce4t"/></mask><g mask="url(#SVGBEjyPrWf)"><path class="wngq-bchh"/><path class="lua71hbvz"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:send-plane-filled" /></template>
