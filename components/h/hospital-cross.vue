<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a-x2mjb-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a-x2mjb-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:hospital-cross" /></template>
