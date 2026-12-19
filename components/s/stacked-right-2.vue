<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e2jz72p7h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e2jz72p7h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stacked-right-2" /></template>
