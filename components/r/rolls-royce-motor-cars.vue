<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7npy0bou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":40};
const content = `<path class="j7npy0bou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:rolls-royce-motor-cars" /></template>
