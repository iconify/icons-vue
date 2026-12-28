<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ptotpp-up.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ptotpp-up"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:diagram-sankey" /></template>
