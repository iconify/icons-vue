<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sz1i0h5am.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sz1i0h5am"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drop-shadow-up-left" /></template>
