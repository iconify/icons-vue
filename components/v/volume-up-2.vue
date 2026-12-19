<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nlw1a86ru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nlw1a86ru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:volume-up-2" /></template>
