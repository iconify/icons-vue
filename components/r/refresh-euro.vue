<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ucn05fbsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ucn05fbsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-euro" /></template>
