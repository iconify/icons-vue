<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c_3wbwhht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c_3wbwhht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bill-chart" /></template>
