<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/ttreygbsg.css';
import '../../css/v/vakh37eby.css';
import '../../css/c/c3wgojkty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ttreygbsg"/><path class="vakh37eby wm-a"/><path class="c3wgojkty wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:clock-plus" /></template>
