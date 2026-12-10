<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv9qcacyl.css';
import '../../css/l/lppcq15os.css';
import '../../css/p/pxs4cphfa.css';
import '../../css/s/s5co7sbnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="lppcq15os"/><path class="pxs4cphfa"/><path class="s5co7sbnl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cr-4x3" /></template>
