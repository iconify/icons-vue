<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kjnh1mbna.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kjnh1mbna"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-network" /></template>
