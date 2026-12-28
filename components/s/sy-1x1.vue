<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mst3afbdz.css';
import '../../css/w/wa7hudb5j.css';
import '../../css/g/gl_1tcc4d.css';
import '../../css/j/jbz0e7j1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mst3afbdz"/><path class="wa7hudb5j"/><path class="gl_1tcc4d"/><path class="jbz0e7j1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:sy-1x1" /></template>
