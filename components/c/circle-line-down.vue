<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjufn9b_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjufn9b_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-line-down" /></template>
