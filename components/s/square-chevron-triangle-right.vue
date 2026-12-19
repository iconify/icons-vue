<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uh60i0byu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uh60i0byu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-triangle-right" /></template>
