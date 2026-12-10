<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j54h8mrjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="j54h8mrjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:route-fill" /></template>
