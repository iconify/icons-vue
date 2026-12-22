<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/y/yobz3k_8s.css';
import '../../css/l/lbq_m-8jk.css';
import '../../css/a/a2qpj5b-s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="yobz3k_8s"/><path class="lbq_m-8jk"/><path class="a2qpj5b-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:chess-queen-duotone" /></template>
