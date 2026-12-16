<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zbl4isbuj.css';
import '../../css/z/zmkw-mbkx.css';
import '../../css/n/nd_k5jy7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":390,"height":390};
const content = `<g class="zbl4isbuj"><path clip-rule="evenodd" class="zmkw-mbkx"/><path class="nd_k5jy7p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:netlify-light" /></template>
