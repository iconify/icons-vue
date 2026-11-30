<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d11i84beg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d11i84beg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-o" /></template>
