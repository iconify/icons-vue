<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_3yammho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y_3yammho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-double-right" /></template>
