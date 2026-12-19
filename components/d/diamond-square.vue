<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cmv38_j9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cmv38_j9f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-square" /></template>
