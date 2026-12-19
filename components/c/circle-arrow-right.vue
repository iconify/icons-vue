<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o58hc1avv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o58hc1avv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-right" /></template>
