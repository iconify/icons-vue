<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pksy2bccv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pksy2bccv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-diagram" /></template>
