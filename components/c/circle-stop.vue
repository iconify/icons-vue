<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8xhztb5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8xhztb5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-stop" /></template>
