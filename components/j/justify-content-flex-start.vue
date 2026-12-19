<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/llu_57bar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="llu_57bar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:justify-content-flex-start" /></template>
