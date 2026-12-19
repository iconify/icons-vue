<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zn6-q3vxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zn6-q3vxg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-down-line" /></template>
