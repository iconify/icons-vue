<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_l-p1bke.css';
import '../../css/g/gtgd75byf.css';
import '../../css/v/vzsbxy3cw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_l-p1bke"/><path class="gtgd75byf"/><path class="vzsbxy3cw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-right" /></template>
