<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9o9fxtna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="y9o9fxtna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:vomiting-face-in-circle-outline" /></template>
