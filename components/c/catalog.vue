<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfx9s8j-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfx9s8j-w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:catalog" /></template>
