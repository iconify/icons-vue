<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ot88rr5rm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ot88rr5rm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-count" /></template>
