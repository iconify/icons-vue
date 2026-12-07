<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r3-gambso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r3-gambso"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chevrons-to-axis-horizontal" /></template>
