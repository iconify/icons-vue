<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bxwtykbon.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bxwtykbon"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:ai-sparkle" /></template>
