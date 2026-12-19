<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mcuy90bic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mcuy90bic"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-horiz-space-around" /></template>
