<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kg9x0evnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="kg9x0evnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pen-with-line" /></template>
