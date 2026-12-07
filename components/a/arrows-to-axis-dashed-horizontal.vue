<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kyi43iblt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kyi43iblt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:arrows-to-axis-dashed-horizontal" /></template>
