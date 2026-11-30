<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_zh9lm5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_zh9lm5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:symfony-logo-filled" /></template>
