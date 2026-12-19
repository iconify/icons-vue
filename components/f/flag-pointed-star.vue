<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d8hfa5bae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d8hfa5bae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-pointed-star" /></template>
