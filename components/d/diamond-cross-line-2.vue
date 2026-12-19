<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bv59r--8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bv59r--8l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-cross-line-2" /></template>
