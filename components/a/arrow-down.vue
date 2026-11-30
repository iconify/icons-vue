<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yzqrh82je.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yzqrh82je"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down" /></template>
