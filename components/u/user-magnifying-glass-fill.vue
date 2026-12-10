<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yl-2veb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="yl-2veb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-magnifying-glass-fill" /></template>
