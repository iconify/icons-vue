<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r5hizl1zt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r5hizl1zt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:triangle" /></template>
