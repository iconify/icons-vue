<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dyrc7zb3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dyrc7zb3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-line-down" /></template>
