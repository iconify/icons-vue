<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ztwxz2bas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ztwxz2bas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:smiling-face-with-eyeglasses-in-circle-outline" /></template>
