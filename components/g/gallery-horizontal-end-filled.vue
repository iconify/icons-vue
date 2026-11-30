<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mpqdqb5zd.css';
import '../../css/v/vpt066koo.css';
import '../../css/p/pejvi_t2c.css';
import '../../css/b/bxa1b1bso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mpqdqb5zd"/><path class="vpt066koo"/><path class="pejvi_t2c"/><path class="bxa1b1bso"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gallery-horizontal-end-filled" /></template>
