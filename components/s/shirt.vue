<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6j53c2pj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6j53c2pj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:shirt" /></template>
