<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e78cyactg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e78cyactg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wrench" /></template>
