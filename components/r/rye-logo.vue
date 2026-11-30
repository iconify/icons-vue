<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afhg0nitl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afhg0nitl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rye-logo" /></template>
