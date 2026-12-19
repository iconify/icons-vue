<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tg8c0o6ml.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tg8c0o6ml"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-in-up-left" /></template>
