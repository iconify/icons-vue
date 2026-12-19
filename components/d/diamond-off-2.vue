<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_rltbbix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x_rltbbix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-off-2" /></template>
