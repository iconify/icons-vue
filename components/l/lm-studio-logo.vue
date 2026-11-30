<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to48lgbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="to48lgbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lm-studio-logo" /></template>
