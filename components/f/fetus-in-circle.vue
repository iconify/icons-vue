<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u_qt1sbhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="u_qt1sbhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:fetus-in-circle" /></template>
