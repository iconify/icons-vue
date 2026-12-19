<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni4xll7nl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni4xll7nl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signal-full" /></template>
