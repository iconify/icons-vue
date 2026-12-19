<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x-qe8ubul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x-qe8ubul"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-split-cells-horiz" /></template>
