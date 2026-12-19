<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/josmm4nce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="josmm4nce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-error-2" /></template>
