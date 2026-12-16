<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kbmq0kbgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="kbmq0kbgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:clock-face" /></template>
