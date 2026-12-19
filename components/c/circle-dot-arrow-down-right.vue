<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hi8-bubrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hi8-bubrv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-down-right" /></template>
