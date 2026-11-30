<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h0j22hbdp.css';
import '../../css/e/efo6l1bxv.css';
import '../../css/a/a3lcwhy9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h0j22hbdp"/><path class="efo6l1bxv"/><path class="a3lcwhy9p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:type-on-path" /></template>
