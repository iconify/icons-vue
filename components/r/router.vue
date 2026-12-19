<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o37do4bui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o37do4bui"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:router" /></template>
