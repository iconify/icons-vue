<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lv05-nswh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lv05-nswh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:exercism-logo" /></template>
