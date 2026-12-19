<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/km6_86b3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="km6_86b3k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-triangle-left-flip" /></template>
