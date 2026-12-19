<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eiq0r4b1m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eiq0r4b1m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top-left-right" /></template>
