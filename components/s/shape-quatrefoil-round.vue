<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6o6qgbsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6o6qgbsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-quatrefoil-round" /></template>
