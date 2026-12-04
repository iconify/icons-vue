<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo7u1y8ac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":560,"height":560};
const content = `<path clip-rule="evenodd" class="lo7u1y8ac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:radius-dark" /></template>
