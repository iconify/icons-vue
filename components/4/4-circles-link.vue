<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v40x-ab4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v40x-ab4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-link" /></template>
