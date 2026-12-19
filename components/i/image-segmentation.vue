<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a80201b1m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a80201b1m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:image-segmentation" /></template>
