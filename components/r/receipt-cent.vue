<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w_jkatblo.css';
import '../../css/k/ks898cm1q.css';
import '../../css/k/kgj-2cc9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w_jkatblo"/><path class="ks898cm1q"/><path class="kgj-2cc9w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:receipt-cent" /></template>
