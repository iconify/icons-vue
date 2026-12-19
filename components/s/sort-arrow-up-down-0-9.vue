<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/llwrz_bjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="llwrz_bjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-up-down-0-9" /></template>
