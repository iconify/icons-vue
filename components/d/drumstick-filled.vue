<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zb4j08ljp.css';
import '../../css/m/m0hm6ki6x.css';
import '../../css/s/s66x2ubmk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zb4j08ljp"/><path class="m0hm6ki6x"/><path class="s66x2ubmk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:drumstick-filled" /></template>
