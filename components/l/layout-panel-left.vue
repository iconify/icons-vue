<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sy_j-n15h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sy_j-n15h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-left" /></template>
