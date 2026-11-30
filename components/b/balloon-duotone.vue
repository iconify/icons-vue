<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rupc0hv-a.css';
import '../../css/a/ax7dfccfy.css';
import '../../css/a/ao5zf8bxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rupc0hv-a"/><path class="ax7dfccfy"/><path class="ao5zf8bxq"/><path class="rupc0hv-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:balloon-duotone" /></template>
