<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s2xh7utdb.css';
import '../../css/e/em7m-f5ww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s2xh7utdb"/><path class="em7m-f5ww"/><path class="s2xh7utdb"/><path class="em7m-f5ww"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rectangle-circle-duotone" /></template>
