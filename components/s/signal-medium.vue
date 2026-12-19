<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f96vvcbew.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f96vvcbew"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:signal-medium" /></template>
