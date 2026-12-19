<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d9fz5c2ot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d9fz5c2ot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-right-line" /></template>
