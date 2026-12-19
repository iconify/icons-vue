<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bb_t7-yfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bb_t7-yfz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mug-2" /></template>
