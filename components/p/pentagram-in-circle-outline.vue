<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ktng84buq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ktng84buq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pentagram-in-circle-outline" /></template>
