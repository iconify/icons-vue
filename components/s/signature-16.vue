<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kdtkkobkj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="kdtkkobkj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:signature-16" /></template>
