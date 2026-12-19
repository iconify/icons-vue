<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6djt1brn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6djt1brn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-focus-dot" /></template>
