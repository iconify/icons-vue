<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e5fot2b8w.css';
import '../../css/e/ep-2zachu.css';
import '../../css/f/f-bp2hbkn.css';
import '../../css/o/opkjgccpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e5fot2b8w"/><path class="ep-2zachu"/><path class="f-bp2hbkn"/><path class="opkjgccpe"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sword" /></template>
