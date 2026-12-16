<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mumhwrbms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mumhwrbms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hot-dog-gloss" /></template>
