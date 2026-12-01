<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxfqq3ylz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nxfqq3ylz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rating-18-plus-filled" /></template>
