<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xv-va0bxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xv-va0bxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-diagram-2" /></template>
