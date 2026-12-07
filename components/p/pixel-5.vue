<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hpb_i-w8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="hpb_i-w8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pixel-5" /></template>
