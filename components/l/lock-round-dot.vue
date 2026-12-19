<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jr-to6hyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jr-to6hyf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-round-dot" /></template>
