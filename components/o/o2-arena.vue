<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3x1hm6tb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3x1hm6tb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:o2-arena" /></template>
