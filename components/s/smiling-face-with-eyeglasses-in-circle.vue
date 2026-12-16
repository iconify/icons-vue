<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_hqy8b-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="p_hqy8b-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:smiling-face-with-eyeglasses-in-circle" /></template>
