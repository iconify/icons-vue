<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vo4x1obyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vo4x1obyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-quadrilateral-right" /></template>
