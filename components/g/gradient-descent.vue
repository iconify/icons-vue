<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1n67tb5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1n67tb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gradient-descent" /></template>
