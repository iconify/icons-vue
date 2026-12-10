<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oz_krrb6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="oz_krrb6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-warning-bold" /></template>
