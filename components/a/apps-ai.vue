<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k45x74boc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k45x74boc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-ai" /></template>
