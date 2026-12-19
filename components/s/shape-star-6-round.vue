<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6lji9bhe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6lji9bhe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star-6-round" /></template>
