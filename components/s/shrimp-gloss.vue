<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dpva0_m4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dpva0_m4q wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shrimp-gloss" /></template>
