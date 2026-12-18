<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gev5u1_sl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gev5u1_sl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-up" /></template>
