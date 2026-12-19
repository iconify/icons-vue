<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j6c5qi6aa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j6c5qi6aa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-vert" /></template>
