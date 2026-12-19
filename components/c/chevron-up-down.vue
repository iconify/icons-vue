<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e2d11qbme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e2d11qbme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-down" /></template>
