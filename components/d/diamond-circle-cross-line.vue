<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fda9xomry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fda9xomry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-circle-cross-line" /></template>
