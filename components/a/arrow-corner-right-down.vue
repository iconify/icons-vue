<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g4w2cbbem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g4w2cbbem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-right-down" /></template>
