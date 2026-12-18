<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zfvacrbup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zfvacrbup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-up" /></template>
