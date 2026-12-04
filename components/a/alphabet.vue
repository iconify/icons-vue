<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g613_70yb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":297,"height":72};
const content = `<path class="g613_70yb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:alphabet" /></template>
