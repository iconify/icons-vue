<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpht0m5tp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpht0m5tp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hundred-points" /></template>
