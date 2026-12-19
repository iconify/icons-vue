<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s72p3etbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s72p3etbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-3" /></template>
