<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g-xyxu4ds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g-xyxu4ds primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:deepseek-duotone" /></template>
