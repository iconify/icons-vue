<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/or4y755qz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="or4y755qz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circles-cover-diagonal-2" /></template>
