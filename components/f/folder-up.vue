<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/a3ljklbqr.css';
import '../../css/a/axwtrubaf.css';
import '../../css/i/iwzh9qanb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="a3ljklbqr"/><path class="axwtrubaf"/><path class="iwzh9qanb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:folder-up" /></template>
