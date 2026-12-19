<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rzbiiy5cf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rzbiiy5cf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-dot" /></template>
