<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/so7639bqv.css';
import '../../css/g/g9c4ykb9u.css';
import '../../css/w/wqfx3ybur.css';
import '../../css/c/c1_g3ojiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="so7639bqv"/><path class="g9c4ykb9u"/><path class="wqfx3ybur"/><path class="c1_g3ojiy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-right-exit-duotone" /></template>
