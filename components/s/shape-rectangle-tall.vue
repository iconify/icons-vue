<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gg8qpebdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gg8qpebdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-rectangle-tall" /></template>
