<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-jt9b1yh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-jt9b1yh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carets-from-axis-dashed-horizontal" /></template>
