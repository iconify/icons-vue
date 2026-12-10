<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z5g37hbqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="z5g37hbqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sun-moon" /></template>
