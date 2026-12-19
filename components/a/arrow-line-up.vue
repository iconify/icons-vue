<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z1u4icc-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z1u4icc-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-line-up" /></template>
