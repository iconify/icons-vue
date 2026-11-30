<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ksai72zoa.css';
import '../../css/o/oakk4fbrw.css';
import '../../css/k/kljc1h33o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ksai72zoa"/><path class="oakk4fbrw"/><path class="kljc1h33o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:utensils" /></template>
