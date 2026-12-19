<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/slcuu8bfh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="slcuu8bfh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-horiz-distribute-end" /></template>
