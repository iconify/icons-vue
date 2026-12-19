<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e1tzyw-ne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e1tzyw-ne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-big-plus" /></template>
