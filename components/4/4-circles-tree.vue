<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sx2v0q2iu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sx2v0q2iu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-tree" /></template>
