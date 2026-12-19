<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cy30jpb8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cy30jpb8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-concave-vert" /></template>
