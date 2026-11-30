<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l2-57ebpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2-57ebpe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:funnel" /></template>
