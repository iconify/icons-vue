<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qexwz3bbx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qexwz3bbx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-attachment" /></template>
