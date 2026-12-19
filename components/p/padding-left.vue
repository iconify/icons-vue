<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pvz4cdcdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pvz4cdcdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:padding-left" /></template>
