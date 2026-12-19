<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xnx461efp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xnx461efp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-left-right" /></template>
