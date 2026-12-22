<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sh2-95bel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sh2-95bel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chevron-right" /></template>
