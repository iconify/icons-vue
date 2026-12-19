<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ab8r5xshp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ab8r5xshp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-merge-cells-horiz" /></template>
