<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n9mx36b9j.css';
import '../../css/g/g150lp0jx.css';
import '../../css/q/q-i_u5_qs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n9mx36b9j"/><path class="g150lp0jx"/><path class="n9mx36b9j"/><path class="q-i_u5_qs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mask-duotone" /></template>
