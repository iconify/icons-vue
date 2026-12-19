<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cpbbxccup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cpbbxccup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-split-dashed" /></template>
