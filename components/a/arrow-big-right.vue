<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z82v4p0jc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z82v4p0jc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-big-right" /></template>
