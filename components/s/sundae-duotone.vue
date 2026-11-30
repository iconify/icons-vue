<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g-l-a5mnq.css';
import '../../css/l/lyh8c17jd.css';
import '../../css/j/jqoz54sjj.css';
import '../../css/h/hf4medc5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g-l-a5mnq"/><path class="lyh8c17jd"/><path class="jqoz54sjj"/><path class="hf4medc5o"/><path class="lyh8c17jd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sundae-duotone" /></template>
