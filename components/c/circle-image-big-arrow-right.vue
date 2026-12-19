<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/znwwhbb-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="znwwhbb-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-big-arrow-right" /></template>
