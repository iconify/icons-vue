<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ry6xbtbqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ry6xbtbqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-key-open" /></template>
