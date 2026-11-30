<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mvqfzlbxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mvqfzlbxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-down" /></template>
