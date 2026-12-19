<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/llwz8-bva.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="llwz8-bva"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:error" /></template>
