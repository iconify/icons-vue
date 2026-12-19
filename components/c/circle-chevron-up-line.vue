<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ae4_2mn1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ae4_2mn1h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-up-line" /></template>
