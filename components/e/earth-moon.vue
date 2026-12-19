<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-br2bb-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-br2bb-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-moon" /></template>
