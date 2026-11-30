<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/ert_ztnnz.css';
import '../../css/h/hsf3a8bxx.css';
import '../../css/m/m-pv7yp7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ert_ztnnz"/><path class="hsf3a8bxx"/><path class="m-pv7yp7b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:divide" /></template>
