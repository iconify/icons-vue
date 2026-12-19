<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g-bo470yh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g-bo470yh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:laptop-2" /></template>
