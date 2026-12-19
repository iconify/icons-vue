<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xyd9py0cw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xyd9py0cw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-vert-circle" /></template>
