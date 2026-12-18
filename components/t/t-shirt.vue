<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zyrro36cd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zyrro36cd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:t-shirt" /></template>
