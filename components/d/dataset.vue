<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/co7q4ab0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="co7q4ab0q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dataset" /></template>
