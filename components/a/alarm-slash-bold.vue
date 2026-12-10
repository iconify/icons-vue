<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8q2a6bcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="s8q2a6bcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-slash-bold" /></template>
