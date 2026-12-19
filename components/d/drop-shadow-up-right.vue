<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oq8k_jc0a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oq8k_jc0a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drop-shadow-up-right" /></template>
