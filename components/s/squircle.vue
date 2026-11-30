<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivymhjbhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivymhjbhq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:squircle" /></template>
