<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a8te8-jpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a8te8-jpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dropper" /></template>
