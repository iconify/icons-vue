<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrum1wywb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrum1wywb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-right-l" /></template>
