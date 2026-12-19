<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6n1h-btt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6n1h-btt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-down-right" /></template>
